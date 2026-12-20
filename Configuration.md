[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Configure › **Configure a gateway and client** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/配置文件)

[Run the sample pair](#run-the-sample-pair) · [File selection](#file-selection) · [Gateway](#gateway) · [Client](#client) · [Configuration fragments and environment variables](#configuration-fragments-and-environment-variables)

`rfrps.toml` controls gateway listeners and port grants. `rfrpc.toml` selects a gateway and the local application. Try the loopback pair first. This pair leaves the dashboard disabled. See [Operations](https://github.com/HuChengSheng/rfrp/wiki/Operations) to enable it.

[Full field reference](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md) · [Example files](https://github.com/HuChengSheng/rfrp/wiki/Examples) · [Accounts and TLS](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS)

## Run the sample pair

For automatic setup see [Quick start](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start). To try TCP and UDP together, run the [self-contained local demo](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start). The manual TCP example below binds to loopback. It assumes `rfrps` and `rfrpc` are on your `PATH` in each terminal.

The release archive includes [rfrps.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrps.toml) and [rfrpc.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrpc.toml) under `docs/examples/`. Copy both into a **new private directory** and switch to that directory. If you installed the binaries without the examples, download the same files with these commands.

```sh
mkdir -m 700 rfrp-local && cd rfrp-local
base=https://raw.githubusercontent.com/HuChengSheng/rfrp/v0.2.0/docs/examples
curl -fsSLO "$base/rfrps.toml"
curl -fsSLO "$base/rfrpc.toml"
```

Create the key once and validate both files in that directory.

```sh
# Exclusive creation protects an existing key.
umask 077
python3 -c "import secrets; open('connection.key', 'x').write(secrets.token_urlsafe(32))"
rfrps verify -c rfrps.toml
rfrpc verify -c rfrpc.toml
```

Use separate terminals in that directory. If you already have a service on port 8080, skip the first terminal. Otherwise the forwarded HTTP response should be `Hello through rfrp`. Serve only the `public` subdirectory so the key stays private.

```sh
# Terminal 1. Skip if you already have an app on 8080.
mkdir public
printf 'Hello through rfrp\n' > public/index.html
python3 -m http.server 8080 --bind 127.0.0.1 --directory public

# Terminal 2
rfrps -c rfrps.toml

# Terminal 3
rfrpc -c rfrpc.toml

# Terminal 4
rfrps proxies -p 6000
curl -fsS http://127.0.0.1:6000/
```

For separate hosts, copy the **same** key securely to both hosts. Change `listen` on the gateway to a reachable IP and `server` on the client to that address and port. Set `proxy_bind` separately to control who can reach the mapped service. The Connection Key authenticates tunnel peers. Protect the application separately.

## File selection

- `-c FILE` or `--config FILE` selects an existing configuration. For status queries, `rfrpc -c client.toml st` and `rfrpc st -c client.toml` are equivalent. Without arguments each program checks its own basename in the working directory, with `.toml`, `.yaml`, `.yml` or `.json` extensions. Multiple matches require an explicit path. An empty, unreadable or invalid file stops startup. Use a private directory owned by the service user or root.
- First use without a file creates `rfrps.toml` on the gateway. On the client, run `rfrpc -s HOST -m 6000:8080` to create `rfrpc.toml` after registration. Save and shortcut overrides use TOML. Native input is UTF-8, up to 4 MiB. Unknown fields are rejected.
- Place root keys before the first table header. A dotted field such as `auth.method` means `method` under `[auth]`. Each `[[services]]` starts a new mapping. Relative credential, certificate and static directory paths start at the configuration directory. Relative log paths start at the process working directory.

| Both files | Default | Meaning |
|---|---|---|
| `schema_version` | `1` | Integer. The only supported native schema version. |
| `mode` | `"native"` | Use `"frp"` only with a [launch file](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility) containing `[compat]`. Use `--mode frp` for a raw frp file. |
| `includes` | `[]` | Ordered list of fragment filenames. Place it before the first table. |

## Gateway

[rfrps.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrps.toml) · [Device example](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/mtls/rfrps.toml)

| Root key | Default | Example and effect |
|---|---|---|
| `listen` | `"0.0.0.0:7443"` | Control and work listener. Use a local IP and port, e.g. `"[::]:7443"`. TCP by default, UDP when using QUIC. |
| `direct_ports` | Unset | Two distinct UDP observation ports on the gateway listen IP, e.g. `[7444, 7445]`. Required for direct PTCP or VNET. |
| `proxy_bind` | `"0.0.0.0"` | IP only. `"127.0.0.1"` restricts every mapping to a local caller such as a reverse proxy. |
| `gateway_ca_file` | Unset | Issuer CA bundle for the gateway's own leaf. Set it when client and gateway certificates use different CAs. |
| `auto_reload_tls` | `false` | Watch gateway certificate files. Supply `gateway_ca_file` or `tls.ca_file` for verification. A replacement must expire later and keep the same names, trust roots and issuers. |
| `disconnect_on_device_expiry` | `false` | mTLS only. `true` closes active sessions at device certificate expiry. New handshakes always check validity. |
| `accept_backend_reports` | `false` | Allow private TCP and UDP destination reports with mutual TLS device grants. Enable only when needed. |
| `grants` | `[]` | Standalone mTLS or plaintext SCRAM grants. Omit when using `[auth]`. |
| `routes` | `[]` | Shared TCP, HTTP, HTTPS or TCPMUX listeners. Each `[[routes]]` maps a destination to a service. |
| `port_limits` | `[]` | Bidirectional caps for gateway ports, one rule per port. |
| `private_services` | `[]` | Authorize device access per provider, service and protocol. See [reload gateway private rules](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes). |
| `ssh` | Off | Separate public-key login for OpenSSH reverse TCP forwarding. |
| `metrics` | Off | [Prometheus metrics](https://github.com/HuChengSheng/rfrp/wiki/Operations) on an independent loopback listener. |

## Client

[rfrpc.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrpc.toml) · [Device example](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/mtls/rfrpc.toml)

| Root key | Default | Example and effect |
|---|---|---|
| `server` | Required | Gateway `host:port`, e.g. `"edge.example.net:7443"` or `"[::1]:7443"`. Only the `-s` shortcut adds a missing port. |
| `client_id` | Instance label | Quick setup generates and saves it. When omitted in a manual account configuration, a random label is generated at startup and retained across reloads and reconnects. For a stable label, set 1–64 ASCII letters, digits, `.`, `_` or `-`. This field grants no permissions. Omit for standalone device grants. |
| `server_name` | Host from `server` | DNS name or IP covered by the gateway certificate in file or mTLS mode. Automatic token TLS uses its own name. Omit for plaintext. |
| `local_status` | `true` | Allow same-user local status and info queries and [client drain and stop commands](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes). |
| `local_reload` | `false` | Requires `local_status`. Permit local target changes. Quick setup enables it when saving a new file. |
| `dynamic_services` | `false` | Requires `local_reload`. Add, remove, move or change compression of services and update PTCP/PUDP access listeners. Quick setup enables it for new saved files. |
| `store_file` | Unset | Enable [persistent mappings](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes). Requires `dynamic_services`. Relative to the main file. |
| `dynamic_backends` | `false` | Requires `local_reload`. Change backend type, credentials or settings. Add `dynamic_services` for new services. The alias `dynamic_plugins` is also accepted. Use one spelling. |
| `dynamic_pool` | `false` | Requires `local_reload`. Change the client's requested standby count on reload. |
| `dynamic_pool_limit` | `false` | Accept live changes to the gateway pool cap. All clients still accepting work must opt in. |
| `dynamic_ports` | `false` | Suspend unauthorized mappings and reactivate them when access is restored. By default, an unauthorized fixed port rejects the batch. Use `services.port = 0` for automatic assignment. |
| `reload_ca_on_reconnect` | `false` | mTLS only. Re-read the CA file before a new login. A failed read causes a retry. |
| `auto_renew_device` | `false` | Standalone or named mTLS only. Trust the enrollment CA via `tls.ca_file` and allow writing to the certificate directory. Installing a verified replacement triggers a reconnect. |
| `services` | `[]` | Up to 64 mappings per session. An empty list opens no application ports. |
| `access` | `[]` | Loopback listeners for PTCP and PUDP, or links to authorized virtual peers. |
| `vnet.address` | Unset | Local virtual IP and prefix. Required for VNET only. |

The client combines the main file, fragments and Store into one login message. Up to 64 services and 64 access entries are allowed. Each native control message can carry **64 KiB of JSON**, excluding its 4-byte length prefix. If `rfrpc verify -c rfrpc.toml` reports a frame size error, shorten service or provider names on both ends or split the mappings across clients with distinct identities. Splitting a file into fragments alone does not reduce the message size.

## Configuration fragments and environment variables

Keep frequently edited services and routes in separate files. The loader appends entries from `includes` in order after the root entries, then validates the combined configuration. Existing name and port conflict rules apply. Keep authentication methods, transport settings, gateway listeners and reload switches in the root. Fragments can grant device access, so restrict write access just as you would for the root.

| Role | Lists allowed in fragments |
|---|---|
| `rfrpc` | `services`, `access` |
| `rfrps` | `routes`, `private_services`, `port_limits`, `grants` |

Each fragment needs at least one entry. You can mix TOML, JSON and YAML. Use at most 64 fragments and 4 MiB total including the root. Use explicit filenames relative to the main configuration directory. Parent traversal, duplicate files and recursive includes are rejected. Wildcards are not expanded. Relative credential, certificate and static directory paths still start at the **main configuration directory**.

```toml
# client.toml
includes = ["rules/site.toml"]
server = "127.0.0.1:7443"
client_id = "studio"
local_reload = true

[auth]
method = "token"
token_env = "RFRP_KEY"
```

```toml
# rules/site.toml
[[services]]
name = "site"
type = "http"
port = 18080
target = { env = "RFRP_BACKEND" }
```

Copy the [split example](https://github.com/HuChengSheng/rfrp/tree/v0.2.0/docs/examples/split) with its `rules/` directory. The [gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/split/gateway.toml) loads the [HTTP route](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/split/rules/http.toml) and the [client](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/split/client.toml) loads the [site](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/split/rules/site.toml). Start an HTTP backend on local port 8080, then run this local demo in **one shell** so both processes inherit the same temporary key.

```sh
export RFRP_KEY="$(openssl rand -base64 32)"
export RFRP_BACKEND=127.0.0.1:8080
rfrps verify -c gateway.toml
rfrpc verify -c client.toml
rfrps -c gateway.toml &
gateway_pid=$!
rfrpc -c client.toml &
client_pid=$!
# Wait for registration, then check the route and the selected service.
curl -fsS --retry 6 --retry-connrefused --retry-delay 1 -H 'Host: site.example.test' http://127.0.0.1:18080/
rfrpc -c client.toml st -n site
# Stop only this demo before trying the next one.
kill "$client_pid" "$gateway_pid"
wait "$client_pid" "$gateway_pid"
unset RFRP_KEY RFRP_BACKEND
```

`{ env = "NAME" }` reads a complete scalar value. Strings containing `${NAME}` stay literal. Variable names may contain ASCII letters, digits and underscores, up to 128 bytes, and cannot start with a digit. Values must be nonempty UTF-8 without control characters, up to 4096 bytes. Use decimal digits for port numbers. Missing variables or invalid types fail validation.

| Scope | Fields supporting environment references |
|---|---|
| Gateway root | `listen`, `proxy_bind` |
| Gateway `routes` / `port_limits` | Route `port`, `host`, `client` and `service`, rate limit `port` |
| Client root | `server`, `client_id` |
| Client `transport` | `dns_server` |
| Client `services` | `name`, `port` (including its `listen` alias), `target` |
| Gateway `private_services` and client `access` | `provider`, `service` |

Use `auth.token_env` or `auth.token_file` for the Connection Key. Ordinary fields may appear in status output or logs, so never reference secrets there. Restart after changing the shell or container environment. Keep secret values out of the repository.

The same [reload rules](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes) apply to fragments. Preview client changes with `rfrpc reload -c client.toml --dry-run` and device grants with `rfrps reload grants --dry-run`. An invalid candidate leaves the previous state active. Run `verify -c FILE` on the root in the service environment for details. For TOML, JSON and YAML, diagnostics identify the fragment, local field and, when available, its line and column. You can [reload shared routes online](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes) on existing ports. Clients can [reload private access listeners](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes).

In a client reload error, `includes[0]` means the first file in `includes`. For example, `includes[0] at line 11, column 6 [services[1].port]` points to the second service in that fragment. A `count` range points back to the original declaration. `Store services[0].port` refers to the first service in the Store. Check `rfrpc store ls` and the file mappings for a conflict. A missing field may point to the parent section.

When [backing up the configuration](https://github.com/HuChengSheng/rfrp/wiki/Installation), keep the main file, fragments and credentials together with their relative paths intact. Recreate any external files and environment variables on the new host.

---

**Related guides**　[Accounts and TLS](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) · [TCP and UDP mappings](https://github.com/HuChengSheng/rfrp/wiki/Services) · [Live configuration changes](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes)
