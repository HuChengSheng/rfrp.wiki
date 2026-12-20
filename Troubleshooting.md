[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Operate › **Troubleshooting** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/故障排查)

[Start with the failing request](#start-with-the-failing-request) · [The process will not start](#the-process-will-not-start) · [The client keeps reconnecting](#the-client-keeps-reconnecting) · [Login succeeds but the application fails](#login-succeeds-but-the-application-fails) · [A reload or Store update was rejected](#a-reload-or-store-update-was-rejected) · [Dashboard and local commands](#dashboard-and-local-commands)

## Start with the failing request

For a native v0.2.0 mapping such as TCP 6000 → HTTP 8080, work from the gateway towards the application. Use the same OS account and configuration paths as the running programs. The CLI can work even if the dashboard is disabled.

```sh
# Gateway host
rfrps --version
rfrps status
rfrps ts
rfrps proxy -p 6000
rfrps ev -j

# Private host
rfrpc --version
rfrpc info -c rfrpc.toml -j
rfrpc st -c rfrpc.toml
```

| Observation | Next check |
|---|---|
| No control session | Gateway address, transport, TLS and account credentials |
| Session online, mapping missing | Port grant, port conflict, service name or health check |
| Mapping running, public request fails | Gateway binding and publication, then the backend from the client network |
| Application works but the CLI fails | OS account, management channel and configuration path |

## The process will not start

Check the exact file in the same working directory and environment used by the service. Run only the command for that host.

```sh
rfrps verify -c rfrps.toml
rfrpc verify -c rfrpc.toml
```

For frp files, use `rfrps --mode frp verify -c frps.toml` or `rfrpc --mode frp verify -c frpc.toml`. A successful offline check cannot confirm that a port is free, a network path is open or a credential helper will return the right value.

- **Unknown field or incorrect type.** Read the file, field, line and column in the diagnostic. Arrays start at zero. `services[1]` refers to the second service. `includes[0]` is the first included fragment. Missing values can point to a parent section. Put top-level TOML fields before the first table.

- **Ambiguous configuration.** Supply `-c` with one path. Confirm that systemd and Docker read the same file you edited. For file-based credentials and certificates, preserve paths relative to the configuration.

- **`GLIBC_… not found` or `Exec format error`.** Compare `uname -m` with the archive suffix. Linux releases use glibc. Choose the matching package, container or target-specific build.

### Docker reports permission denied

For a restarting gateway, use a temporary container with the same mounts. These checks show identity, paths and permissions without printing the key.

```sh
docker compose run --rm --no-deps --entrypoint id gateway
docker compose run --rm --no-deps --entrypoint stat gateway -c '%u:%g %a %n' /etc/rfrp /etc/rfrp/rfrps.toml
docker compose run --rm --no-deps gateway verify -c /etc/rfrp/rfrps.toml
```

UID 65532 needs permission to enter each directory and read the file. A file owned by `root` with mode `0600` will normally block that UID. For rootful Docker with ordinary ID mapping, install a private copy owned by the service or give it a trusted group with `0640` files and `0750` directories. Rootless engines can use different host IDs.

In v0.2.0 a key permissions warning leaves the mount unchanged. Generating configuration or writing a renewed device certificate requires write access. Static configuration and in-memory gateway certificate rotation work with a read-only mount. A writable Store needs its own writable directory for staging and replacement.

## The client keeps reconnecting

Read `last_failure.code` and `last_failure.hint` from `rfrpc info -j` while the failure is present. Successful login clears this record. Identical warnings may appear only once per 30 seconds.

| Code | What to do |
|---|---|
| `connection_refused` | Check the gateway listener, `server` and published TCP 7443. For QUIC use UDP 7443. |
| `dial_timeout`, `network_unreachable` | Check routing and firewall rules from the client. If `transport.source_ip` is set, that IP must exist on the client. |
| `proxy_refused` or proxy status `407` | Confirm the proxy address and credentials. `proxy_hop = 0` means the first hop. Check `proxy_source` and `proxy_hops` in the running client. |
| `tls_unknown_issuer`, `tls_name_mismatch`, `tls_validity` | Verify CA trust, `server_name`, certificate dates and both clocks. |
| `tls_protocol`, `login_protocol` | Confirm native mode on both ends and matching transport settings. Upgrade v0.1.1 native peers together. Use `--mode frp` with an official peer. |
| `login_failed`, `mtls_login_failed` | Check the exact account name and matching token, certificate or grant. A named login does not retry with global credentials. |

**A message requiring exactly 43 characters** usually indicates an older native binary. Check both versions. v0.2.0 accepts a key generated by `openssl rand -base64 32`, including the trailing `=`. Use the same line on both sides. Custom keys require at least 16 characters and at most 512 bytes. Avoid all digits, repeated patterns, control characters and outer whitespace.

## Login succeeds but the application fails

### The gateway rejected a mapping

On the gateway, run `rfrps proxy -p 6000`, `rfrps quota` and `rfrps ev -j`. For a named account, also run `rfrps usr office`, replacing `office` with the actual account.

- `port_not_granted` means the port is outside the effective grant or reserved. Named accounts can use only the intersection of the global and account port ranges. Control, dashboard and metrics listeners reserve their ports.

- `port_unavailable` means the selected port could not be bound. Check `proxy_bind`, other mappings and host listeners. `automatic_port_unavailable` means no suitable free port was found. For automatic allocation, read the current port from `rfrpc st`.

- `device_online` means another session is using this identity. Give concurrent account clients different `client_id` values. Standalone mTLS and SCRAM grants do not allow `client_id`. Stop the other session or provision a separate device grant. `route_not_granted` means the gateway has no matching shared route for that service, account or client, protocol and port.

### The mapping is running

Check the backend from the client network first, then the public application from an allowed visitor. The following commands assume an HTTP service on the same host as a non-containerized client.

```sh
# Private host
curl -fsS http://127.0.0.1:8080/
# Visitor host. Replace the address with your gateway.
curl -fsS http://192.168.1.3:6000/
```

Inside Docker, `127.0.0.1` points to the current container. Use `origin:8080` for the demo backend. The demo publishes port 6000 on the gateway host’s loopback interface. Run its test locally or configure an authenticated reverse proxy.

For UDP, send a datagram with the expected protocol. Use `rfrps udp 6000 -j` to check sources and drops. TCP success does not verify UDP publication. For HTTPS with a Host or SNI rule, request the configured domain so the gateway can select the route.

## A reload or Store update was rejected

A startup-only field can produce this diagnostic. Restore its running value in the file or perform a planned restart.

```text
Configuration reload rejected
  Field       main configuration at line 2, column 13 [listen]
  Reason      This setting is read at startup
  Action      Restore its running value or restart rfrps to apply the change.
The running configuration remains unchanged.
```

With local status enabled, `rfrpc --mode native -c rfrpc.toml info -j` can still inspect the running instance after an invalid edit. Correct the file, validate it and review the preview before applying.

```sh
rfrpc verify -c rfrpc.toml
rfrpc reload -c rfrpc.toml --dry-run -j
# Replace PREVIEW_ID with the ID returned by this client.
rfrpc reload -c rfrpc.toml --if-preview PREVIEW_ID
rfrpc status -c rfrpc.toml
```

- Enable `local_reload` at startup for target changes and `dynamic_services` for mapping or compression changes. Client address, credentials, transport and Store path changes need a restart.

- For stale Store revisions, read `rfrpc store ls -j` again. A timed-out write may already have succeeded. When draining, the client rejects Store writes and reloads.

## Dashboard and local commands

| Symptom | Check |
|---|---|
| Dashboard unreachable | `rfrps info -j`, the `[web]` listener and container address. A loopback listener in a container cannot be reached by publishing its port alone. |
| Lost dashboard password | For generated `password_hash`, run `rfrps admin reset -c rfrps.toml` and restart. A non-interactive reset writes `.rfrps-admin-reset`. Collect it privately and remove it. For `web.password`, edit the protected file and restart. |
| 403 or repeated login prompts | Check permissions, session expiration, the reverse proxy’s Host, scheme and Origin. Use the dashboard password. Repeated failures can trigger a one-minute rate limit. |
| 404 on a detail page | Refresh the list. The original mapping or connection may have ended. Use events and port traffic to examine recent activity. |
| 503 in a loaded console | Check the gateway process and route to the management listener. Reopen the dashboard after recovery. |
| Client CLI reports no management endpoint | Run as the service user, use the exact `-c` path and check `local_status`. In Compose run the CLI inside the corresponding container. |

If you still need help, share the version, deployment type, sanitized error code, timestamp and reproduction steps. Omit Connection Keys, private keys, cookies and raw configuration. For exact settings see the [native reference](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md) or [frp guide](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/frp.md).

---

**Related guides**　[CLI, dashboard and monitoring](https://github.com/HuChengSheng/rfrp/wiki/Operations) · [Docker and Compose](https://github.com/HuChengSheng/rfrp/wiki/Docker) · [Accounts and TLS](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS)
