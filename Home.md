**rfrp v0.2.0** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/中文首页) · [Examples by use case](https://github.com/HuChengSheng/rfrp/wiki/Examples) · [Troubleshooting](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting)

**rfrp is a reverse proxy written in Rust.** Run `rfrps` on a reachable gateway and `rfrpc` next to your application. The client opens an outbound tunnel, so the application host can stay behind a router without an inbound port rule.

[Download v0.2.0](https://github.com/HuChengSheng/rfrp/releases/tag/v0.2.0) · [Run the local demo](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start) · [Deploy with Docker](https://github.com/HuChengSheng/rfrp/wiki/Docker) · [Use an existing frp setup](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility)

## Choose a starting point

| What do you want to do? | Start here |
|---|---|
| Try rfrp without exposing a port | [Quick start](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start) checks TCP, UDP and a live mapping change on loopback. |
| Deploy to two machines | [Install the binaries](https://github.com/HuChengSheng/rfrp/wiki/Installation) or [run two containers](https://github.com/HuChengSheng/rfrp/wiki/Docker), then [configure each end](https://github.com/HuChengSheng/rfrp/wiki/Configuration). |
| Keep an official frpc or frps | Choose a [replacement direction](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility) and check the [58 features](https://github.com/HuChengSheng/rfrp/wiki/Compatibility-Matrix) against frp v0.72.0. |
| Restore a broken mapping | Follow the [troubleshooting guide](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting) from the backend to the gateway and the caller. |

> **Upgrading from v0.1.1?** Upgrade the gateway and all native clients together. The native protocols cannot be mixed. Keep a matching set of binaries and configuration for [rollback](https://github.com/HuChengSheng/rfrp/wiki/Installation).

## Follow a request

```mermaid
flowchart LR
    U["Browser"] -->|"HTTP :6000"| G["rfrps · gateway"]
    C["rfrpc · private host"] -->|"Outbound TLS 1.3 :7443"| G
    G -.->|"Request over tunnel"| C
    C -->|"HTTP :8080"| A["Local app"]
```

In this example the visitor uses port **6000**. The client initiates the tunnel to port **7443** on the gateway. Allow inbound connections to that port from the client. The application listens on **8080** on the private side. TLS on the tunnel protects the middle hop. Set up HTTPS for browsers separately. For access limited to selected clients, use [private services](https://github.com/HuChengSheng/rfrp/wiki/Private-Access).

## Find a recipe

| Task | Guides |
|---|---|
| Pick a starting configuration | [Example files](https://github.com/HuChengSheng/rfrp/wiki/Examples) · [Configuration layout](https://github.com/HuChengSheng/rfrp/wiki/Configuration) · [Accounts and TLS](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) |
| Forward traffic | [TCP and UDP](https://github.com/HuChengSheng/rfrp/wiki/Services) · [HTTP, HTTPS and load balancing](https://github.com/HuChengSheng/rfrp/wiki/Web-Routing) · [Built-in backends](https://github.com/HuChengSheng/rfrp/wiki/Backends) |
| Connect private networks | [PTCP, PUDP and VNET](https://github.com/HuChengSheng/rfrp/wiki/Private-Access) · [SSH forwarding](https://github.com/HuChengSheng/rfrp/wiki/SSH) · [QUIC, WebSocket, proxies and compression](https://github.com/HuChengSheng/rfrp/wiki/Transports) |
| Operate a gateway | [Monitor traffic](https://github.com/HuChengSheng/rfrp/wiki/Operations) · [Change mappings live](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes) · [Check exposure](https://github.com/HuChengSheng/rfrp/wiki/Security) |
| Develop with rfrp | [Rust SDK](https://github.com/HuChengSheng/rfrp/wiki/Rust-SDK) · [Source code](https://github.com/HuChengSheng/rfrp/tree/v0.2.0) · [Historical benchmark methodology](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/performance.md) |

## Gateway dashboard

[![Example gateway with clients, mapped ports and traffic](https://raw.githubusercontent.com/wiki/HuChengSheng/rfrp/images/dashboard.png)](https://github.com/HuChengSheng/rfrp/wiki/Operations)

The screenshot uses sample data. Open [Operations](https://github.com/HuChengSheng/rfrp/wiki/Operations) to trace a client to its mappings and active connections, or inspect port traffic after a connection closes.
