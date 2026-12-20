[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Integrate › **Embed rfrp in Rust** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/Rust开发指南)

[Build a two-process example](#build-a-two-process-example) · [Configure and run](#configure-and-run) · [Integrate the host lifecycle](#integrate-the-host-lifecycle) · [Connect to an existing frp deployment](#connect-to-an-existing-frp-deployment)

Use [rfrp-client 0.2.0](https://crates.io/crates/rfrp-client/0.2.0) to connect a Rust application to a gateway. Use [rfrp-server 0.2.0](https://crates.io/crates/rfrp-server/0.2.0) to accept tunnels inside your own service. Install only the side your application runs. The project below includes both so you can try the complete path locally.

| Mode | Client | Gateway | Compatible peer |
|---|---|---|---|
| Native | `NativeClient::start` | `NativeGateway::load` | Native rfrp v0.2.0 |
| frp | `Client::start_frp` | `Gateway::load_frp` | Official frp v0.72.0 or rfrp in frp mode |

The v0.1.1 SDK exposed only the frp API. The v0.1.1 and v0.2.0 native protocols cannot communicate. Use matching versions for both native endpoints.

## Build a two-process example

Use a new private directory with a Rust toolchain, a C/C++ compiler, CMake and Perl. The examples use Rust 1.97.1. The shell commands also use OpenSSL, Python 3 and curl.

```sh
umask 077
set -C
mkdir -p src/bin www
openssl rand -base64 32 > native.key
printf 'hello from Rust\n' > www/index.html
```

Create `Cargo.toml`. The exact pins keep this demonstration on the published version.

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

Save the gateway as `src/bin/gateway.rs`. The host runs the Tokio event loop and handles shutdown. Obtain the read-only observer before transferring ownership to the serving future.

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

Save the client as `src/bin/agent.rs`. Registration runs in the background. Check both the session and the requested mapping before advertising readiness.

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

## Configure and run

Save `gateway.toml` beside `Cargo.toml`. The gateway uses a TLS 1.3 certificate held in memory. Only account `demo` can connect, and it may publish only port 6000.

```toml
listen = "127.0.0.1:7443"
proxy_bind = "127.0.0.1"

[auth]
allow_ports = ["6000"]

[auth.users.demo]
token_file = "native.key"
```

Save `agent.toml` in the same directory. The client resolves the credential path relative to its configuration file.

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

Run `cargo build --bins` once. Then run each command in a separate terminal in the project directory.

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

Expect `hello from Rust`. The readiness check confirms registration. The HTTP request confirms the backend responds. Stop the agent, gateway and HTTP service with Ctrl+C. Keep `native.key` outside source control.

## Integrate the host lifecycle

- **Client.** Keep the handle alive. `status()` reads local state. `health().await` also asks the gateway about routing. Enable `local_reload` before startup to use `reload(true, None)` and apply a reviewed `preview_id` with `reload(false, Some(id))`. Use `close().await` to cancel reconnects and join the worker.
- **Gateway.** Poll `serve_network()` to bind the listeners. Dropping the future stops serving. Use `observer.live("clients", None)` for the first page, then supply `next_cursor`. Restart pagination on a stale cursor. Keep the separate `users()`, `private_policy()`, `shared_routes()` and `site_certificates()` handles with the trusted host. When available, these handles accept `preview().await` and `apply(id).await` using the gateway's `previewId`.
- **Configuration.** The SDK reads existing files and leaves CLI and signal handling to the host. Native gateways require the Web and metrics listeners to be disabled. External credential commands are disabled in embedded hosts. The native SSH listener can be enabled with `[ssh]`.

## Connect to an existing frp deployment

Use the [frp client example](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/sdk/rust/client/examples/client.rs) or [frp gateway example](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/sdk/rust/server/examples/server.rs) with [frp configuration files](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/frp.md#try-it-on-one-machine). Both hosts require TLS and either a nonempty token or OIDC. The client must verify the gateway's certificate. Relative frp credential paths start at the process working directory.

For `Client`, `wait_applied(1)` confirms local application of the initial routes. Check `status()` for remote rejections. `drain(grace)` withdraws the routes and waits for assigned streams. Disable the frp client's management listeners, Store and VirtualNet, and the frp gateway's SSH, management and metrics endpoints.

For in-process frp peers, pair `Client::start_virtual` with `Gateway::serve`, or manage separate leases through `serve_pool`. A virtual-only gateway can still open real application ports. See the [client guide](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/sdk/rust/client/README.md), [gateway guide](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/sdk/rust/server/README.md) and the published [client](https://docs.rs/rfrp-client/0.2.0/rfrp_client/) and [gateway](https://docs.rs/rfrp-server/0.2.0/rfrp_server/) APIs.

---

**Related guides**　[Examples by use case](https://github.com/HuChengSheng/rfrp/wiki/Examples) · [Configure a gateway and client](https://github.com/HuChengSheng/rfrp/wiki/Configuration) · [Run with frp](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility)
