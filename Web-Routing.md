[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **Web routing and load balancing** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/网站路由)

Share one gateway port (such as `80`, `443`, or `6000`) across multiple sites by defining `[[routes]]` on `rfrps` and matching services on `rfrpc`.

Ports `80` and `443` fall outside the default range of `1024–65535`. Include the required ports in the global and applicable account `allow_ports` lists and grant the process permission to bind them. Check for inactive route warnings even if `verify` succeeds.

## 1. HTTP routing by hostname & path

```toml
# rfrps.toml (ensure allow_ports includes 6000)
[[routes]]
type = "http"
port = 6000
host = "app.example.com"    # Supports single-level wildcards *.example.com
path = "/"                  # Optional prefix such as "/api"
client = "studio"           # Use user = "office" for named accounts
service = "web"
```

```toml
# rfrpc.toml (with top-level client_id = "studio")
[[services]]
name = "web"
type = "http"
port = 6000
target = "http://127.0.0.1:8080"
```

## 2. Three HTTPS modes

| Mode | Gateway `[[routes]]` | Client `[[services]]` |
|---|---|---|
| **Terminate on gateway** (`path` routing, HTTP/2, `basic_auth`) | `type = "https"` with `cert_file` & `key_file` | `type = "https"`, `target = "http://127.0.0.1:8080"` |
| **SNI passthrough to backend** | `type = "https"`, omit certs | `type = "https"`, `target = "127.0.0.1:8443"` |
| **SNI passthrough, terminate on client** | `type = "https"`, omit certs | `type = "https"` with `cert_file` & `key_file`, `target = "http://127.0.0.1:8080"` |

- Hot-reload route rules: `rfrps reload routes --dry-run -j` + `--if-preview <ID>`.
- Rotate gateway-terminated site certificates online: replace PEM files and run [`rfrps reload vhost`](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#rotate-site-certificates-online).
- Share one port across TCP targets over HTTP `CONNECT`: see [`type = "tcpmux"`](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#shared-tcp-over-connect).

## 3. Load balancing & health checks

Add `replicas` and health probes to any `[[routes]]` rule (see [Load balancing and health checks](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#load-balancing-and-health-checks)):

```toml
[[routes]]
type = "http"
port = 6000
host = "app.example.com"
client = "studio"
service = "web"
weight = 2
replicas = [{ client = "studio-2", service = "web", weight = 1 }]
balance = "round_robin"     # "round_robin" | "least_conn" | "ip_hash"
health_path = "/ready"      # HTTP probe expecting 2xx (omit for TCP probes)

[routes.health]
interval_secs = 5
timeout_ms = 3000
failures = 2
successes = 1
```

Clients can check live gateway health status anytime with `rfrpc st -H`.
