[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Configure › **Configure a gateway and client** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/配置文件)

Edit **`rfrps.toml`** on your public server and **`rfrpc.toml`** on your private machine (full field tables are in the [native configuration reference](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md)).

## 1. Minimal working pair

In a new directory, run `umask 077` and then `openssl rand -base64 32 > connection.key` once. Securely copy the same key to the other host. Put it beside each configuration and replace the example gateway address. This pair does not enable the dashboard.

**Gateway `rfrps.toml`**

```toml
schema_version = 1
listen = "0.0.0.0:7443"       # Tunnel listener for rfrpc ("127.0.0.1:7443" for local loopback tests)
proxy_bind = "0.0.0.0"        # Interface for mapped ports ("127.0.0.1" for local reverse proxies)

[auth]
token_file = "connection.key"
allow_ports = ["6000"]
```

**Client `rfrpc.toml`**

```toml
schema_version = 1
server = "203.0.113.10:7443"  # Public gateway IP or hostname
client_id = "studio"
local_status = true
local_reload = true
dynamic_services = true

[auth]
token_file = "connection.key"

[[services]]
name = "web"
type = "tcp"
port = 6000
target = "127.0.0.1:8080"
```

Validate offline with `rfrps verify -c rfrps.toml` and `rfrpc verify -c rfrpc.toml`, then run `rfrps -c rfrps.toml` and `rfrpc -c rfrpc.toml`.

## 2. Key top-level settings

- **TOML ordering**: Place all top-level keys before the first `[table]` header. Relative paths for keys, certs, and includes resolve from the **main config file's directory**.
- **Gateway**: `listen` (default `"0.0.0.0:7443"`), `proxy_bind` (default `"0.0.0.0"`), `direct_ports` (UDP pair for direct PTCP/VNET), `[[routes]]`, `[[port_limits]]`, `[[private_services]]`, `[web]`, `[metrics]`, `[ssh]`.
- **Client**: `server` (required), `client_id`, `local_status` (default `true`), `local_reload`, `dynamic_services`, `store_file` (persistent CLI Store), `[[services]]`, `[[access]]`. Omit `client_id` for standalone mTLS device grants and SCRAM.

## 3. Includes & environment variables

In the [split example](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/docs/examples/split), the gateway loads routes with top-level `includes = ["rules/http.toml"]`. The client loads services with `includes = ["rules/site.toml"]`. Set the same `RFRP_KEY` on both hosts. On the client also run `export RFRP_BACKEND=127.0.0.1:8080`, then [verify both files](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#configuration-fragments-and-environment-variables).

Reference environment variables in supported fields (`listen`, `server`, `port`, `host`, `target`):

```toml
[[services]]
name = "site"
type = "http"
port = 18080
target = { env = "RFRP_BACKEND" }
```

(For connection secrets, use `auth.token_env = "RFRP_KEY"` or `auth.token_file`.)

---

**Related**: [Accounts and TLS](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) · [TCP and UDP mappings](https://github.com/HuChengSheng/rfrp/wiki/Services) · [Live configuration changes](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes)
