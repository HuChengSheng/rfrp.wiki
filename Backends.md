[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **Built-in backends** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/内置后端)

[Serve a static file](#serve-a-static-file) · [HTTP bridges](#http-bridges) · [HTTP and SOCKS5 forward proxies](#http-and-socks5-forward-proxies) · [Unix sockets and TLS termination](#unix-sockets-and-tls-termination)

Start with the [manual TCP pair](https://github.com/HuChengSheng/rfrp/wiki/Configuration). Keep the gateway, `connection.key` and the client settings above `[[services]]`. Stop the example client and **replace** the original service section. Verify and restart. Try the first three choices separately because they all use port 6000.

## Serve a static file

Use the following commands in a fresh example directory. If `public/index.html` already exists, keep your file and skip this step.

```sh
mkdir public
printf 'rfrp docs OK\n' > public/index.html
```

```toml
[[services]]
name = "docs"
port = 6000

[services.files]
# Create public/index.html beside the client configuration.
root = "public"
strip_prefix = "docs"
list_directory = false
# Set both credentials together if the site needs HTTP Basic authentication.
# user = "reader"
# password = "REPLACE_WITH_A_UNIQUE_PASSWORD"
```

`services.files.root` must be an existing directory. Use `/docs/` to serve `public/index.html` directly. A request for `/docs/index.html` redirects to the directory. `strip_prefix` defaults to empty and takes a relative URL prefix without a leading slash, trailing slash, `.` or `..` segments. `list_directory` defaults to `false`. `user` and `password` default to empty. Configure both together, with no colon in the username. Never put keys under `root`.

```sh
rfrpc verify -c rfrpc.toml
rfrpc -c rfrpc.toml
# In another terminal
curl -fsS http://127.0.0.1:6000/docs/
```

A new site returns `rfrp docs OK` without an application on port 8080. On a 404, check `strip_prefix` and the file path under `root`.

## HTTP bridges

```toml
[[services]]
name = "web"
listen = ":6000"
target = "http://127.0.0.1:8080"

[services.http]
# Optional HTTP settings for a dedicated port or a shared web route.
host_header_rewrite = "app.example.net"
# Re-evaluate the target for each request on a persistent connection.
target_per_request = true

[services.http.request_headers]
X-Forwarded-By = "rfrpc"
```

Use these options with an `http://` or `https://` target. Set `cert_file`, `key_file` and `ca_file` directly under `[[services]]` before `[services.http]`.

| Field under `[services.http]` | Default | Effect |
|---|---|---|
| `enable_http2` | `true` for client termination | Allow HTTP/2 via ALPN. Only for client termination. |
| `backend_http2` | `false` | Use HTTP/2 to the origin. Enable only for an HTTP/2-capable origin. |
| `host_header_rewrite` | Empty | Override Host, e.g. `"app.example.net"`. This does not change the dial address. |
| `request_headers` | Empty map | String pairs. Set Host with the previous field. Framing and connection headers such as Content-Length and Upgrade are rejected. |
| `target_per_request` | `false` | Requires `local_reload = true`. After a target change, new requests on existing HTTP connections use the new origin. In-flight requests finish on the old one. |

Start the HTTP origin on 8080. Request `http://127.0.0.1:6000/` and inspect Host and `X-Forwarded-By` at the origin. To share a port among sites, see [Web routing](https://github.com/HuChengSheng/rfrp/wiki/Web-Routing).

## HTTP and SOCKS5 forward proxies

```toml
[[services]]
name = "restricted"
listen = ":6000"

[services.forward]
# Change to "socks5" for a SOCKS5 TCP proxy. Omit services.target.
protocol = "http"
user = "operator"
password = "REPLACE_WITH_A_UNIQUE_PASSWORD"
allow_targets = ["127.0.0.1:8080", "[::1]:8080"]
max_connections = 16
```

Replace the example password before startup. Keep these proxies on a trusted network. The visitor’s connection to the gateway can expose credentials. Tunnel encryption covers only the rfrpc–rfrps link.

| Field under `[services.forward]` | Default | Effect |
|---|---|---|
| `protocol` | Required | `"http"` or `"socks5"`. Both require credentials. |
| `user`, `password` | Required | Nonempty. HTTP usernames cannot contain `:`. SOCKS5 limits each to 1–255 bytes. |
| `allow_targets` | Required | Nonempty array of explicit IP and port pairs. DNS answers are filtered against the list. No wildcards or port zero. |
| `max_connections` | `64` | 1–65535 simultaneous connections. |
| `ca_file` | System roots | `http` only. Applies to absolute HTTPS URLs. CONNECT tunnels pass the TLS connection through. |

Test against the local HTTP origin on port 8080. Enter the proxy password when curl prompts. `--noproxy ""` prevents local proxy exclusions from bypassing the test.

```sh
curl -fsS --noproxy "" --proxy http://127.0.0.1:6000 --proxy-user operator http://127.0.0.1:8080/
```

## Unix sockets and TLS termination

Relative paths start at the client configuration directory. Change the gateway’s existing `auth.allow_ports` to `["6001", "6002"]`, verify and restart. Provide the socket, certificate, private key and TCP origin before enabling both services. Avoid exposing privileged interfaces such as the Docker control socket.

```toml
# A TCP visitor reaches a Unix socket on a Unix client.
[[services]]
name = "unix"
port = 6001
target = "unix:echo.sock"

# Terminate visitor TLS on the client before opening the raw TCP backend.
[[services]]
name = "secure"
port = 6002
target = "127.0.0.1:9000"
cert_file = "visitor.crt"
key_file = "visitor.key"
```

On Linux, use `target = "unix:@echo"` for an abstract socket. The backend must share the client's network namespace. Use `target = "unix:./@echo"` for a filesystem socket named `@echo`. Native TCP health checks use the same address resolution.

Run `rfrpc st secure -T` for separate success, failure and timeout counts for visitor TLS handshakes and backend TCP dials. Use `rfrpc st secure -T -j` for the `tls2raw` object. A failed or timed-out handshake never opens the backend. A target-only change keeps the registration's counters. Removing and re-adding the service or logging in again resets them.

---

**Related guides**　[Web routing and load balancing](https://github.com/HuChengSheng/rfrp/wiki/Web-Routing) · [Deployment security checklist](https://github.com/HuChengSheng/rfrp/wiki/Security) · [Live configuration changes](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes)
