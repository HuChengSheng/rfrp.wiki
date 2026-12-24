[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Integrate › **Run with frp** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/frp兼容模式)

Pass `--mode frp` on the Rust side so **rfrp v0.3.1** loads your existing `frps.toml` / `frpc.toml` directly and interoperates with **official frp v0.72.0** on one or both ends (default control port `7000`).

| Deployment | Server command | Client command |
|---|---|---|
| Replace client only | `frps -c frps.toml` | `rfrpc --mode frp -c frpc.toml` |
| Replace server only | `rfrps --mode frp -c frps.toml` | `frpc -c frpc.toml` |
| Replace both ends, keep frp configs | `rfrps --mode frp -c frps.toml` | `rfrpc --mode frp -c frpc.toml` |

## Minimal example

Templates live in [`docs/examples/frp/`](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/docs/examples/frp) (full single-machine walkthrough in [Try it on one machine](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp.md#try-it-on-one-machine)):

```toml
# frps.toml
bindAddr = "0.0.0.0"
bindPort = 7000
allowPorts = [{ single = 6000 }]
auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "frp.token"
transport.tls.force = true
transport.tls.certFile = "gateway.crt"
transport.tls.keyFile = "gateway.key"
```

```toml
# frpc.toml
serverAddr = "203.0.113.10"
serverPort = 7000
auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "frp.token"
transport.tls.enable = true
transport.tls.trustedCaFile = "gateway.crt"
transport.tls.serverName = "localhost"  # Local example. Use the DNS name on your gateway certificate.

[[proxies]]
name = "web"
type = "tcp"
localIP = "127.0.0.1"
localPort = 8080
remotePort = 6000
```

## Key migration checks

- **TLS enforced by default**: `rfrps --mode frp` requires TLS by default (confirm legacy `frpc` does not set `transport.tls.enable = false`); configure `trustedCaFile` or `useSystemCa = true` on `rfrpc` to verify the server.
- **Safer defaults**: `rfrpc` rejects OIDC `insecureSkipVerify = true`; non-loopback `webServer` listeners require TLS and credentials; `rfrpc st` works via local IPC without opening a web port.
- **Recipes & settings**: [TCP, HTTP, HTTPS, UDP, STCP, XTCP & plugin examples](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp-examples.md) · [Templates, pooling, load balancing & monitoring](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp-settings.md).

## Using existing files

When you prefer not to modify service CLI flags, point `rfrpc -c launch.toml` at a small wrapper file:

```toml
schema_version = 1
mode = "frp"

[compat]
target = "0.72.0"
config_file = "frpc.toml"
```

Before rolling back to official `frpc` / `frps`, run `rfrpc --mode frp verify --upstream -c frpc.toml` to flag any `rfrp*` extension fields.

### Dynamic mappings in frp mode

Set `store.path = "frpc.store"` at the top of `frpc.toml` (with `webServer` enabled) to preserve frp's Store file format and `/api/store/*` endpoints (use a writable directory and keep it separate from native `store_file`).

Configure authentication for the Web API. Use `GET` and `POST` on `/api/store/proxies` or `/api/store/visitors` to list or create entries. Use `PUT` and `DELETE` on a named entry such as `/api/store/proxies/web` or `/api/store/visitors/laptop`. Include a JSON body for `POST` and `PUT`. See the [Store API guide](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp-settings.md#store).

---

**Next**: [58-feature compatibility matrix](https://github.com/HuChengSheng/rfrp/wiki/Compatibility-Matrix)
