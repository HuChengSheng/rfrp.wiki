**rfrp v0.3.1** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/中文首页) · [Quick start](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start) · [Examples](https://github.com/HuChengSheng/rfrp/wiki/Examples) · [Troubleshooting](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting)

**rfrp is a high-performance, frp-compatible reverse proxy written in Rust.** Run `rfrps` on a public server and `rfrpc` beside your private service. The client dials an outbound TLS 1.3 tunnel so the private network needs no public IP or inbound router rule.

[Download v0.3.1](https://github.com/HuChengSheng/rfrp/releases/tag/v0.3.1) · [Deploy with Docker](https://github.com/HuChengSheng/rfrp/wiki/Docker) · [Use with official frp](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility) · [Benchmarks](https://github.com/HuChengSheng/rfrp/blob/main/docs/performance.md)

Downloads and demos target v0.3.1. The guides and [configuration reference](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md) use the latest documentation on the main branch. Instructions for later versions are marked separately.

## How a request flows

```mermaid
flowchart LR
    U["Visitor Browser/CLI"] -->|"Service port :6000"| G["Public server rfrps"]
    C["Private host rfrpc"] -->|"Outbound TLS 1.3 tunnel :7443"| G
    G -.->|"Forwarded over tunnel"| C
    C -->|"Local dial :8080"| A["Local app"]
```

- **Tunnel port (`7443` by default)**: Where `rfrpc` connects to `rfrps`.
- **Service port (e.g. `6000`)**: Where external users reach your forwarded service (or keep it completely unexposed with [Private services](https://github.com/HuChengSheng/rfrp/wiki/Private-Access)).

## Choose a starting point

| Goal | Start here |
|---|---|
| Forward a port in 30 seconds | [Quick start](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start) (two-command setup + local demo script) |
| Install binaries or containers | [Installation & upgrades](https://github.com/HuChengSheng/rfrp/wiki/Installation) · [Docker & Compose](https://github.com/HuChengSheng/rfrp/wiki/Docker) |
| Write configs & isolate accounts | [Configuration](https://github.com/HuChengSheng/rfrp/wiki/Configuration) · [Accounts & TLS](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) · [Examples](https://github.com/HuChengSheng/rfrp/wiki/Examples) |
| Forward TCP/UDP, websites, or private nets | [TCP & UDP mappings](https://github.com/HuChengSheng/rfrp/wiki/Services) · [Web routing & load balancing](https://github.com/HuChengSheng/rfrp/wiki/Web-Routing) · [Private access & VNET](https://github.com/HuChengSheng/rfrp/wiki/Private-Access) · [SSH forwarding](https://github.com/HuChengSheng/rfrp/wiki/SSH) |
| Mix with or migrate from official frp | [frp compatibility](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility) (`--mode frp`) · [58-feature matrix](https://github.com/HuChengSheng/rfrp/wiki/Compatibility-Matrix) |
| Monitor, reload live & troubleshoot | [Operations](https://github.com/HuChengSheng/rfrp/wiki/Operations) · [Live changes](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes) · [Troubleshooting](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting) · [Security checklist](https://github.com/HuChengSheng/rfrp/wiki/Security) |
| Embed in a Rust application | [Rust SDK guide](https://github.com/HuChengSheng/rfrp/wiki/Rust-SDK) |

> **Upgrade note**: In native mode, run **v0.3.1** on both the gateway and all clients (native v0.2.0 / v0.1.1 protocols are not wire-compatible; see [Installation](https://github.com/HuChengSheng/rfrp/wiki/Installation)).

## Built-in web dashboard

[![Gateway dashboard overview](https://raw.githubusercontent.com/wiki/HuChengSheng/rfrp/images/dashboard.png)](https://github.com/HuChengSheng/rfrp/wiki/Operations)
