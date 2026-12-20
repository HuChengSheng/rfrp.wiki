[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Operate › **Live configuration changes** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/在线变更)

[Prepare a working mapping](#prepare-a-working-mapping) · [Change the backend without restarting](#change-the-backend-without-restarting) · [Add a second mapping from the CLI](#add-a-second-mapping-from-the-cli) · [Change gateway policy](#change-gateway-policy) · [Drain, stop and recover](#drain-stop-and-recover)

Use a **file reload** when a service already lives in TOML. Use the **Store** for mappings you want to manage from the CLI and keep after a restart. For maintenance, **drain** the client before stopping it. These steps use native rfrp v0.2.0.

## Prepare a working mapping

Start in a new private directory with the [gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/dual/gateway.toml) and [client](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/dual/client.toml) examples saved as `gateway.toml` and `client.toml`. They restrict traffic to loopback, authorize ports 6000 and 6001 for account `office`, and enable the Store. This exercise uses the TCP mapping `web`. Leave the UDP mapping `echo` unchanged.

```sh
umask 077
set -C
openssl rand -base64 32 > office.key
mkdir blue green
printf 'blue\n' > blue/index.html
printf 'green\n' > green/index.html
rfrps verify -c gateway.toml
rfrpc verify -c client.toml
cp client.toml client.toml.initial
```

Run each command below in a separate terminal in that directory. Use the same OS user for the programs and their management commands.

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory blue
python3 -m http.server 8081 --bind 127.0.0.1 --directory green
rfrps -c gateway.toml
rfrpc -c client.toml
```

Wait for `rfrpc st -c client.toml -n web` to show `running`. A request to `http://127.0.0.1:6000/` should return `blue`.

## Change the backend without restarting

In `client.toml`, change **only** the `web` service's `target` from `127.0.0.1:8080` to `127.0.0.1:8081`. Verify the candidate and inspect its changes.

```sh
rfrpc verify -c client.toml
rfrpc reload -c client.toml --dry-run -j
```

Confirm that `changed` contains only `web`. The preview lists service names. Check `client.toml` directly to confirm the new target is `127.0.0.1:8081`. Replace `PREVIEW_ID` in the next command with the client's `preview_id`.

```sh
rfrpc reload -c client.toml --if-preview PREVIEW_ID
rfrpc st -c client.toml -n web
curl --noproxy '*' -fsS http://127.0.0.1:6000/
```

The next request should return `green`. Existing TCP streams keep their original backend for a target-only change. Removing a mapping or moving its port closes its active streams. For a file rollback, restore `client.toml.initial` as `client.toml`, then verify, preview and apply again with the new ID.

## Add a second mapping from the CLI

The example sets the following keys **before** the first table in `client.toml`. For a different deployment, enable them at startup and keep `local_status` enabled.

```toml
local_reload = true
dynamic_services = true
store_file = "routes.store"
```

Check the current `revision`. The sequence below assumes an empty Store at revision 0 and no other writers. If the revision differs, inspect the saved entries before replacing each number.

```sh
rfrpc store ls -c client.toml -j
rfrpc store add preview 6001:8080 -c client.toml --dry-run
rfrpc store add preview 6001:8080 -c client.toml --if-revision 0
curl --noproxy '*' -fsS http://127.0.0.1:6001/
rfrpc store set preview 6001:8081 -c client.toml --if-revision 1
curl --noproxy '*' -fsS http://127.0.0.1:6001/
rfrpc store rm preview -c client.toml --if-revision 2
rfrpc store ls -c client.toml -j
```

Expect `blue`, then `green`, then an empty Store at revision 3. Port 6000 remains mapped. A Store preview validates the entry locally. The gateway checks permissions and port availability on apply. `set` replaces the whole entry. A stale revision rejects a conflicting write.

The Store cannot override a file entry. Apply pending file edits separately. Each client needs a separate Store and a writable directory for its lock and temporary files. In Docker, a Store beside `/etc/rfrp/client.toml` needs a writable `/etc/rfrp` directory mount. You can keep configuration read-only by placing the Store on a different writable, persistent mount. Avoid editing a running client's Store externally.

## Change gateway policy

Edit one group of settings in the gateway's original configuration at a time. For example, after removing the second mapping, change the **office account's** `allow_ports` to `["6000"]`. Leave the global ceiling unchanged.

```sh
rfrps verify -c gateway.toml
rfrps reload users --dry-run -j
# Review affected sessions and substitute data.previewId from the gateway.
rfrps reload users --if-preview PREVIEW_ID
rfrps usr office -j
rfrps proxy -u office
```

Use the matching command for each change. Each gateway preview uses `--dry-run -j` and returns `data.previewId`. Never reuse the client's preview ID or a Store revision here.

| Change | Gateway command or action |
|---|---|
| Global credentials, named accounts and public port permissions | `rfrps reload users` |
| Standalone device grants or private service access rules | `rfrps reload grants` or `rfrps reload private` |
| Routing rules on existing shared listeners | `rfrps reload routes` |
| Tunnel certificate or gateway-terminated site certificates at existing paths | `rfrps reload tls` or `rfrps reload vhost` |
| Standby pool limit | `rfrps reload pool`. Clients still accepting work must opt in with `dynamic_pool_limit`. |
| Listener addresses, SSH keys or a new shared listener port | Restart the gateway. |

After a timeout, inspect `rfrps info -j`, `rfrpc info -c client.toml -j` and live mappings before retrying. A change can already be active. Review a new preview if the file or affected sessions changed. See [reload settings](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#reload) and [Store rules](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#persistent-mappings).

## Drain, stop and recover

For a single maintenance command, run `rfrpc stop -c client.toml --grace 30s`. To inspect the remaining work first, use this sequence instead.

```sh
rfrpc drain -c client.toml
rfrpc info -c client.toml -j
rfrpc stop -c client.toml --grace 30s -j
```

Drain withdraws this client's mappings, closes its access listeners and stops reconnects. Other members of a shared listener keep serving. Existing TCP and PTCP streams can finish. UDP, PUDP, VNET and idle connections do not extend the wait. Check `phase` and `drain_streams`. Reloads and Store writes are disabled during drain. At the grace deadline, remaining streams close. A CLI timeout does not cancel an accepted stop.

Restart the client to accept work again. For Store rollback, use a compensating edit with the current revision or restore a known-good snapshot while stopped. Preserve files, credentials and Store data together before a binary upgrade. Native v0.1.1 and v0.2.0 cannot communicate. Roll back both endpoints with matching configurations, start the gateway first and verify a real request. See [maintenance commands](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/usage.md#drain-and-stop-a-client) and [upgrade and rollback](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/usage.md#upgrade-and-rollback).

---

**Related guides**　[CLI, dashboard and monitoring](https://github.com/HuChengSheng/rfrp/wiki/Operations) · [Examples by use case](https://github.com/HuChengSheng/rfrp/wiki/Examples) · [Troubleshooting](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting)
