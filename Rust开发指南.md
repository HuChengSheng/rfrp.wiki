[首页](https://github.com/HuChengSheng/rfrp/wiki/中文首页) › 集成 › **Rust 嵌入式开发指南** · [English](https://github.com/HuChengSheng/rfrp/wiki/Rust-SDK)

[创建双进程示例](#创建双进程示例) · [配置并运行](#配置并运行) · [在宿主中管理生命周期](#在宿主中管理生命周期) · [接入现有 frp 部署](#接入现有-frp-部署)

使用 [rfrp-client 0.2.0](https://crates.io/crates/rfrp-client/0.2.0) 将 Rust 应用连接到网关，使用 [rfrp-server 0.2.0](https://crates.io/crates/rfrp-server/0.2.0) 在自己的服务中接收隧道连接。实际项目只需依赖自己运行的一端。下面的项目同时包含两端，便于在本机验证完整链路。

| 模式 | 客户端 | 网关 | 支持的对端 |
|---|---|---|---|
| 原生 | `NativeClient::start` | `NativeGateway::load` | 原生 rfrp v0.2.0 |
| frp | `Client::start_frp` | `Gateway::load_frp` | 官方 frp v0.72.0 或运行兼容模式的 rfrp |

v0.1.1 SDK 只提供 frp 兼容接口。v0.1.1 与 v0.2.0 的原生协议无法互通，请让原生模式的两端使用匹配的版本。

## 创建双进程示例

新建并进入私有目录，准备 Rust 工具链、C/C++ 编译器、CMake 和 Perl。示例使用 Rust 1.97.1。终端命令还需要 OpenSSL、Python 3 和 curl。

```sh
umask 077
set -C
mkdir -p src/bin www
openssl rand -base64 32 > native.key
printf 'hello from Rust\n' > www/index.html
```

创建 `Cargo.toml`。示例固定使用已经发布的版本。

```toml
[package]
name = "tunnel-demo"
version = "0.1.0"
edition = "2021"

[dependencies]
anyhow = "1"
rfrp-client = "=0.2.0"
rfrp-server = "=0.2.0"
tokio = { version = "1", features = ["macros", "rt", "signal", "time", "net"] }
```

将网关代码保存为 `src/bin/gateway.rs`。宿主管理 Tokio 运行时和退出信号。先获取只读观察句柄，再将网关所有权交给服务任务。

```rust
use rfrp_server::NativeGateway;

#[tokio::main(flavor = "current_thread")]
async fn main() -> anyhow::Result<()> {
    let gateway = NativeGateway::load("gateway.toml").await?;
    let observer = gateway.observer();
    tokio::select! {
        result = gateway.serve_network() => result,
        signal = tokio::signal::ctrl_c() => {
            signal?;
            let status = observer.query("status", 0)?;
            println!("Active mappings at shutdown: {}", status["proxies"]);
            Ok(())
        }
    }
}
```

将客户端代码保存为 `src/bin/agent.rs`。映射注册在后台进行，对外报告就绪之前，应同时检查会话和目标映射的状态。

```rust
use rfrp_client::NativeClient;
use std::time::Duration;

#[tokio::main(flavor = "current_thread")]
async fn main() -> anyhow::Result<()> {
    let client = NativeClient::start("agent.toml").await?;
    let ready = tokio::time::timeout(Duration::from_secs(20), async {
        loop {
            let status = client.status();
            let web = &status["services"][0];
            if status["phase"] == "online" && web["name"] == "web" && web["status"] == "running" {
                break;
            }
            tokio::time::sleep(Duration::from_millis(200)).await;
        }
    }).await;
    if ready.is_err() {
        client.close().await?;
        anyhow::bail!("Check gateway reachability, account and port permissions");
    }
    println!("Ready on 127.0.0.1:6000");
    tokio::signal::ctrl_c().await?;
    client.close().await
}
```

## 配置并运行

把 `gateway.toml` 保存到 `Cargo.toml` 所在目录。网关使用内存中的 TLS 1.3 证书，仅允许 `demo` 账户登录，该账户只能映射 6000 端口。

```toml
listen = "127.0.0.1:7443"
proxy_bind = "127.0.0.1"

[auth]
allow_ports = ["6000"]

[auth.users.demo]
token_file = "native.key"
```

在同一目录保存 `agent.toml`。客户端从配置文件所在目录解析凭据相对路径。

```toml
server = "127.0.0.1:7443"
client_id = "desktop-01"

[auth]
name = "demo"
token_file = "native.key"

[[services]]
name = "web"
port = 6000
target = "127.0.0.1:8080"
```

先执行一次 `cargo build --bins`。再在项目目录下打开四个终端，每个终端运行一条命令。

```sh
# Terminal 1. Expose only the sample content.
python3 -m http.server 8080 --bind 127.0.0.1 --directory www
# Terminal 2
cargo run --locked --bin gateway
# Terminal 3
cargo run --locked --bin agent
# Terminal 4. Wait for the agent's Ready message.
curl --noproxy '*' -fsS http://127.0.0.1:6000/
```

应收到 `hello from Rust`。就绪检查确认映射已注册，HTTP 请求用于验证后端实际响应。按 Ctrl+C 依次停止客户端、网关和 HTTP 服务。不要将 `native.key` 提交到源码仓库。

## 在宿主中管理生命周期

- **客户端**。保留客户端句柄。`status()` 读取本地状态，`health().await` 还会向网关查询路由状态。启动前启用 `local_reload`，即可调用 `reload(true, None)` 预览，再用 `reload(false, Some(id))` 应用已核对的 `preview_id`。调用 `close().await` 停止重连并等待后台任务结束。
- **网关**。运行 `serve_network()` 才会启动监听，丢弃该 Future 会停止服务。用 `observer.live("clients", None)` 获取第一页，再传回 `next_cursor`。游标失效时从头查询。`users()`、`private_policy()`、`shared_routes()` 和 `site_certificates()` 分别提供独立的重载句柄，请只交给可信宿主。对可用句柄调用 `preview().await`，再将网关的 `previewId` 传入 `apply(id).await`。
- **配置边界**。SDK 读取已有文件，CLI 和信号处理由宿主负责。原生网关需要关闭 Web 与指标监听。嵌入式宿主不能通过 SDK 执行外部凭据命令。原生 SSH 入口可用 `[ssh]` 启用。

## 接入现有 frp 部署

选用 [frp 客户端示例](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/sdk/rust/client/examples/client.rs)或 [frp 网关示例](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/sdk/rust/server/examples/server.rs)，配合 [frp 格式的配置](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/frp_zh.md#在一台机器上试通)。两端都要求 TLS，认证使用非空 Token 或 OIDC。客户端必须验证网关证书。frp 模式的凭据相对路径从进程工作目录解析。

对 `Client` 而言，`wait_applied(1)` 确认初始路由已在本地应用。网关拒绝注册的原因可通过 `status()` 查看。`drain(grace)` 撤销路由并等待已分配的流结束。请关闭 frp 客户端管理监听、Store 和 VirtualNet，以及 frp 网关的 SSH、管理与指标入口。

在进程内使用 frp 时，可以将 `Client::start_virtual` 与 `Gateway::serve` 配对，或用 `serve_pool` 管理独立租约。即使只接受进程内的控制连接，网关的业务映射仍可监听真实端口。详见[客户端指南](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/sdk/rust/client/README_zh.md)、[网关指南](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/sdk/rust/server/README_zh.md)和已发布的[客户端 API](https://docs.rs/rfrp-client/0.2.0/rfrp_client/)及[网关 API](https://docs.rs/rfrp-server/0.2.0/rfrp_server/)。

---

**相关指南**　[按场景查找示例](https://github.com/HuChengSheng/rfrp/wiki/示例索引) · [网关和客户端配置](https://github.com/HuChengSheng/rfrp/wiki/配置文件) · [对接官方 frp](https://github.com/HuChengSheng/rfrp/wiki/frp兼容模式)
