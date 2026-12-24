[首页](https://github.com/HuChengSheng/rfrp/wiki/中文首页) › 集成 › **Rust 嵌入式开发指南** · [English](https://github.com/HuChengSheng/rfrp/wiki/Rust-SDK)

crates.io 提供两个独立的嵌入式包，让你的 Tokio 应用无需启动外部子进程即可直接集成客户端或网关（同时支持 **v0.3.1 原生模式**与 **frp v0.72.0 兼容模式**）：

- **客户端 SDK**：[`rfrp-client = "0.3.1"`](https://crates.io/crates/rfrp-client/0.3.1) · [API 文档](https://docs.rs/rfrp-client/0.3.1/rfrp_client/) · [仓库客户端 SDK 指南](https://github.com/HuChengSheng/rfrp/blob/main/sdk/rust/client/README_zh.md)
- **服务端 SDK**：[`rfrp-server = "0.3.1"`](https://crates.io/crates/rfrp-server/0.3.1) · [API 文档](https://docs.rs/rfrp-server/0.3.1/rfrp_server/) · [仓库服务端 SDK 指南](https://github.com/HuChengSheng/rfrp/blob/main/sdk/rust/server/README_zh.md)

## 1. 嵌入原生客户端（`rfrp-client`）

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

- 常用方法：`client.status()`、`client.health().await`、`client.reload(dry_run, preview_id).await?`、`client.edit_store(...)`、`client.close().await?`。
- `NativeClient::start` 返回后仍会在后台注册。第一次调用 `status()` 时可能还在连接。发送业务请求前，确认 `phase = "online"` 且目标服务的 `status = "running"`。`close()` 取消后台任务并等待资源回收。需要让在途请求完成时，先在宿主应用中排空请求。
- 使用 Store 前设置 `local_reload = true`、`dynamic_services = true` 及可写目录下的 `store_file`。示例端口 `6001` 需在网关全局及适用账户的端口范围内。
- 对接官方 `frps` 时改用 `Client::start_frp("frpc.toml").await?`（凭据生成参考 [frp 本机试通](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp_zh.md#在一台机器上试通)）。

## 2. 嵌入原生网关（`rfrp-server`）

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

- 在调用 `serve_network()` 前可按需获取 `observer()`、`users()`、`shared_routes()`、`private_policy()`、`site_certificates()` 等查询与热重载句柄。
- 接待官方 `frpc` 时改用 `Gateway::load_frp("frps.toml").await?`。

> 原生模式下客户端可操作 Store，网关可选配 SSH 监听。嵌入式 frp 模式不提供 Store 和 frp SSH 网关。两种模式均不启动内置 Web 控制台、Prometheus 监听或外部凭据命令。[客户端示例](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/sdk/rust/client/examples) · [网关示例](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/sdk/rust/server/examples)。
