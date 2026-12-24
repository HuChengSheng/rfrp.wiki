[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **Transports and compression** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/传输与压缩)

`[transport]` controls the tunnel link between `rfrpc` and `rfrps` (forwarding UDP services works over the default TCP tunnel—see the full [Transport reference](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#transport)).

## 1. Choose a tunnel protocol

Match `transport.protocol` on both ends:

| Protocol | When to use | Notes |
|---|---|---|
| `"tcp"` (default) | Standard networks | Open TCP `7443` on the gateway; TLS 1.3 is enabled by default ([plaintext SCRAM](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#plaintext-scram) is opt-in on private links). |
| `"quic"` | Lossy links & multiplexed streams | Set `protocol = "quic"` on both ends and open **UDP `7443`** on the gateway firewall / Docker. |
| `"websocket"` / `"wss"` | Traverse HTTP reverse proxies | Use `"websocket"` behind an HTTP/1.1 proxy forwarding `Upgrade`, or `"wss"` for direct / L4 TLS passthrough (match `websocket_path`, default `"/rfrp"`). |

## 2. Multiplexing & work-connection pool

- **`multiplex`**: Set `multiplex = true` under `[transport]` in `rfrpc.toml` for high-rate short requests, or keep `false` for dedicated connections on bulk transfers. In v0.3.x, individual `[[services]]` can override `multiplex = true / false`.
- **`pool_count`**: Defaults to `4` on the gateway (`0–16`) and `"auto"` on the client to prewarm idle connections on demand.

For native QUIC, keep `--workers auto` for automatic scheduling. With several CPUs, the standalone gateway uses an extra I/O thread for uncompressed transfers with one connected client. Compressed transfers and new transfers with multiple clients use shared workers. The standalone client selects a single thread for one native QUIC configuration with at least one published service and compression off for every service and access entry. Restart after changing compression to reapply this choice. An explicit worker count disables automatic selection.

## 3. Outbound proxies (client only)

When `rfrpc` must traverse an HTTP CONNECT, HTTPS, or SOCKS5 proxy (not supported for QUIC):

```toml
[transport]
# proxy_from_env = true     # Or omit [transport.proxy] and read HTTPS_PROXY / HTTP_PROXY / NO_PROXY
# dns_server = "192.168.1.1"

[transport.proxy]
type = "https"              # "http", "https", or "socks5" (use [[transport.proxy]] for multi-hop)
address = "proxy.example.com:8443"
user = "edge"
password_file = "proxy.pass"
```

## 4. Zstandard compression (client only)

Set `compression` only in `rfrpc.toml` (under `[transport]` or per `[[services]]`):
- `"auto"` (default): Samples savings and skips incompressible blocks automatically.
- `"on"` attempts to compress eligible blocks. Blocks below 1 KiB are skipped. Savings below 10% send the original data.
- `"off"`: Disables compression (best for already-encrypted HTTPS/SSH streams, media archives, or peak throughput).
