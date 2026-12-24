[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Integrate › **frp compatibility matrix** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/兼容性对照表)

Against **official frp v0.72.0**, **rfrp v0.3.1** in `--mode frp` supports **51 of 58 features, with partial support for the remaining 7**, with all 8 proxy types verified in both `rfrpc → frps` and `frpc → rfrps` directions (see the item-by-item table in the [repository compatibility matrix](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp.md#frp-feature-compatibility)).

## 1. Feature coverage summary

| Category | Supported | Partial support & differences |
|---|---|---|
| **Proxies & visitors** | `tcp`, `udp`, `http`, `https`, `tcpmux`, `stcp`, `sudp`, `xtcp` (with STCP fallback) | **NAT hole punching** uses IPv4 candidates only; **VirtualNet** is verified on Linux TUN (no Windows TUN); **SSH tunnel gateway** requires unencrypted host keys and option-free `authorized_keys` lines |
| **Client plugins** | `http2http`, `http2https`, `https2http`, `https2https`, `socks5`, `http_proxy`, `static_file`, `unix_domain_socket`, `tls2raw`, `virtual_net` | Both official `frpc` v0.72.0 and `rfrpc` limit `socks5` to TCP `CONNECT` (`BIND` and `UDP ASSOCIATE` are rejected; use `udp`/`sudp` proxies for UDP) |
| **Auth & transport** | Token (`file`/`exec`/inline), OIDC, TLS / mTLS, TCP & yamux mux, KCP, QUIC, WebSocket / WSS, outbound proxies, wire `v1` / `v2`, per-proxy encryption & Snappy | `rfrps` enforces TLS by default; `rfrpc` rejects OIDC `insecureSkipVerify = true`; `exec` token helpers require `--allow-unsafe=TokenSourceExec` |
| **Traffic & config** | `allowPorts`, auto ports, load-balancer groups, TCP/HTTP health checks, bandwidth limits, PROXY Protocol `v1`/`v2`, client hot reload, [dynamic Store](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility#dynamic-mappings-in-frp-mode), [`--config-dir` & wrapper files](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility#using-existing-files) | Supports TOML/YAML/JSON and legacy INI migration (unknown fields rejected); `rfrps` requires consistent auth/header policies within HTTP load-balancer groups |
| **Management & SDKs** | Local IPC `rfrpc st`, client & gateway Web APIs, traffic counters, server HTTP webhook plugins | **Diagnostics** expose Prometheus `/metrics`, `/healthz`, and Linux CPU profiling (no Go `heap`/`goroutine` pprof); **Rust SDKs** omit Store and SSH listeners in frp mode. Native SDKs support client Store and an optional gateway SSH listener. Neither mode enables embedded Web or metrics listeners |

## 2. Quick preflight commands

```sh
# Check whether rfrp can load your existing frp configs
rfrps --mode frp verify -c frps.toml
rfrpc --mode frp verify -c frpc.toml

# Before rolling back to upstream frp, check for any rfrp-only extension fields
rfrpc --mode frp verify --upstream -c frpc.toml
```

See ready-to-use snippets in [frp proxy examples](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp-examples.md) and [frp settings & operations](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp-settings.md).
