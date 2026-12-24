[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Operate › **Live configuration changes** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/在线变更)

`rfrp` lets you add mappings, update routes, and rotate credentials live without dropping unrelated connections (full table in [Reload reference](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#reload)).

## 1. Manage persistent mappings via CLI Store

Authorize the additional port first. The starter gateway only grants `6000`. To add `6001`, change the existing `[auth]` entry to `allow_ports = ["6000-6001"]`. If a named account has its own list, include both ports there too. Verify, then start the gateway or run `rfrps reload users`.

Check these settings before the first table in `rfrpc.toml`. The starter template already sets the first two. Uncomment only `store_file`. See [Persistent mappings](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#persistent-mappings).

```toml
local_reload = true
dynamic_services = true
store_file = "routes.store"
```

Keep `local_status = true` and give the client write access to the Store directory. Restart it when enabling Store or changing its path. In a second terminal in the client directory, choose an unused name and port.

```sh
rfrpc store add extra 6001:8081
rfrpc store ls
rfrpc store set extra 6001:8082
rfrpc store rm extra
```

If several people edit the Store, read the revision with `rfrpc store ls -j`. Add `--if-revision N` to a write command using that revision for `N`.

## 2. Two-step preview & hot-reload for TOML files

Previewing is optional. To apply only the changes you reviewed, replace `PREVIEW_ID` with the ID returned by `--dry-run -j`.

```sh
# Reload rfrpc.toml (requires local_reload = true, plus dynamic_services = true to add/remove services)
rfrpc verify -c rfrpc.toml
rfrpc reload -c rfrpc.toml --dry-run -j
rfrpc reload -c rfrpc.toml --if-preview PREVIEW_ID
```

**Gateway reload targets:**
- `rfrps reload users`: `[auth]` tokens, `enabled`, and `allow_ports`.
- `rfrps reload routes`: `[[routes]]` rules on existing shared HTTP/HTTPS/TCP listeners.
- `rfrps reload private` / `reload grants`: Private-service allowlists or mTLS device grants.
- `rfrps reload vhost` / `reload tls`: Site TLS or tunnel TLS PEM files replaced in place.

## 3. Graceful drain before maintenance

Before stopping or [upgrading](https://github.com/HuChengSheng/rfrp/blob/main/docs/usage.md#upgrade-and-rollback), withdraw listeners and let active streams finish cleanly (see [Drain and stop a client](https://github.com/HuChengSheng/rfrp/blob/main/docs/usage.md#drain-and-stop-a-client)):

```sh
rfrpc stop -c rfrpc.toml --grace 30s
```
