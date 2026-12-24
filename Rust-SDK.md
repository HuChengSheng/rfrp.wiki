[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Integrate › **Embed rfrp in Rust** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/Rust开发指南)

Two standalone crates on crates.io let you embed either tunnel endpoint inside a Tokio application without spawning child processes (supporting both **v0.3.1 native mode** and **official frp v0.72.0 compatibility mode**):

- **Client SDK**: [`rfrp-client = "0.3.1"`](https://crates.io/crates/rfrp-client/0.3.1) · [docs.rs](https://docs.rs/rfrp-client/0.3.1/rfrp_client/) · [Client SDK guide](https://github.com/HuChengSheng/rfrp/blob/main/sdk/rust/client/README.md)
- **Server SDK**: [`rfrp-server = "0.3.1"`](https://crates.io/crates/rfrp-server/0.3.1) · [docs.rs](https://docs.rs/rfrp-server/0.3.1/rfrp_server/) · [Server SDK guide](https://github.com/HuChengSheng/rfrp/blob/main/sdk/rust/server/README.md)

## 1. Embed a native client (`rfrp-client`)

```rust
use rfrp_client::NativeClient;

#[tokio::main(flavor = "current_thread")]
async fn main() -> anyhow::Result<()> {
    let client = NativeClient::start("rfrpc.toml").await?;
    println!("Status: {}", client.status());
    tokio::signal::ctrl_c().await?;
    client.close().await
}
```

- Lifecycle APIs: `client.status()`, `client.health().await`, `client.reload(dry_run, preview_id).await?`, `client.edit_store(...)`, and `client.close().await?`.
- `NativeClient::start` starts registration in the background. The first `status()` call can show a connecting client. Before sending traffic, wait for `phase = "online"` and `status = "running"` on the intended service. `close()` cancels the worker and waits for cleanup. Drain outstanding requests in your application first if they must finish.
- For Store, set `local_reload = true`, `dynamic_services = true` and `store_file` in a writable directory. Grant port `6001` globally and for the applicable account before using it.
- For frp compatibility mode, call `Client::start_frp("frpc.toml").await?` (see [Try it on one machine](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp.md#try-it-on-one-machine) for local TLS credentials).

## 2. Embed a native gateway (`rfrp-server`)

```rust
use rfrp_server::NativeGateway;

#[tokio::main(flavor = "current_thread")]
async fn main() -> anyhow::Result<()> {
    let gateway = NativeGateway::load("rfrps.toml").await?;
    let observer = gateway.observer();
    tokio::select! {
        res = gateway.serve_network() => res,
        _ = tokio::signal::ctrl_c() => {
            println!("Totals: {}", observer.query("status", 0)?);
            Ok(())
        }
    }
}
```

- Grab `observer()`, `users()`, `shared_routes()`, `private_policy()`, or `site_certificates()` handles before calling `serve_network()`.
- For frp compatibility mode, call `Gateway::load_frp("frps.toml").await?`.

> In native mode the client supports Store operations and the gateway can enable an SSH listener. Embedded frp mode excludes Store and the frp SSH gateway. Both SDKs leave the built-in web console, Prometheus listeners and external credential commands disabled. [Client examples](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/sdk/rust/client/examples) · [Gateway examples](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/sdk/rust/server/examples).
