[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **TCP and UDP mappings** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/端口映射)

Keep the three ports distinct: **gateway `7443`** accepts `rfrpc` tunnels; **gateway `6000`** is the public port visitors dial; **private `8080`** is the local app `rfrpc` forwards to.

## 1. TCP & UDP mappings (can share the same port number)

When `"6000"` is in `allow_ports`, `rfrpc.toml` can map both TCP and UDP on port `6000` (forwarding UDP apps works over the default TCP tunnel; open UDP `6000` in your gateway firewall and Docker `-p 6000:6000/udp`):

```toml
[[services]]
name = "web"
type = "tcp"
port = 6000                 # Equivalent to listen = ":6000"
target = "127.0.0.1:8080"

[[services]]
name = "echo"
type = "udp"
port = 6000
target = "127.0.0.1:8080"
```

Check status with `rfrpc st` or `rfrps proxies -p 6000`; inspect UDP counters on the gateway with `rfrps udp -j`.

## 2. Port ranges & auto-assigned ports

- **Contiguous port range** (authorize `"6000-6002"` on the gateway):
  ```toml
  [[services]]
  name = "worker"
  port = 6000
  count = 3                 # Expands to 6000->8000, 6001->8001, 6002->8002
  target = "127.0.0.1:8000"
  ```
- **Auto-assigned free port**: Set `port = 0` (or CLI `-m 0:8080`) and run `rfrpc st` to read the assigned port.

## 3. Bandwidth caps & visitor source IPs

- **Bandwidth limits**: Add `bandwidth_limit = "2 MiB/s"` inside `[[services]]`, or add `[[port_limits]]` (`port = 6000`, `bandwidth_limit = "8 MiB/s"`) on `rfrps.toml`.
- **PROXY protocol**: When your backend expects PROXY Protocol headers, set `proxy_protocol = "v2"` (or `"v1"` for TCP) under `[[services]]`.

Full field reference: [Services configuration](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#services).
