[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **Built-in backends** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/内置后端)

`rfrpc` ships four built-in backends you can configure directly inside `[[services]]` without running an extra web server or proxy (full field list in [Built-in backends](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#built-in-backends)).

## 1. HTTP bridge (connection reuse & header rewrites)

```toml
[[services]]
name = "web"
port = 6000
target = "http://127.0.0.1:8080"

[services.http]
host_header_rewrite = "app.internal"
[services.http.request_headers]
X-Forwarded-By = "rfrpc"
```

## 2. Static file server

Serve a local folder over HTTP (keep keys and config files outside `root`):

```toml
[[services]]
name = "docs"
port = 6000

[services.files]
root = "public"
strip_prefix = "docs"       # Optional: maps /docs/a.html -> public/a.html
list_directory = false
# user = "reader"           # Optional HTTP Basic auth (set together with password)
# password = "REPLACE_ME"
```

## 3. Authenticated HTTP / SOCKS5 forward proxy

Requires non-empty credentials and an explicit `allow_targets` allowlist:

```toml
[[services]]
name = "proxy"
port = 6000

[services.forward]
protocol = "http"           # Or "socks5"
user = "operator"
password = "REPLACE_WITH_STRONG_PASSWORD"
allow_targets = ["127.0.0.1:8080", "192.168.1.10:3000"]
max_connections = 32
```

## 4. Unix sockets & client TLS termination

```toml
# Forward to a Unix stream socket on the client ("unix:@echo" for Linux abstract sockets)
[[services]]
name = "local-sock"
port = 6001
target = "unix:app.sock"

# Terminate visitor TLS on rfrpc and forward plaintext TCP to the target
[[services]]
name = "tls-to-raw"
port = 6002
target = "127.0.0.1:9000"
cert_file = "visitor.crt"
key_file = "visitor.key"
```
