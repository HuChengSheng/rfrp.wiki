[首页](https://github.com/HuChengSheng/rfrp/wiki/中文首页) › 集成 › **对接官方 frp** · [English](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility)

只需给 Rust 端加上 `--mode frp`，**rfrp v0.3.1** 即可直接读取现有的 `frps.toml` / `frpc.toml`，与**官方 frp v0.72.0** 单端或双端互通（默认隧道控制端口为 `7000`）。

| 部署组合 | 服务端启动命令 | 客户端启动命令 |
|---|---|---|
| 只换客户端 | `frps -c frps.toml` | `rfrpc --mode frp -c frpc.toml` |
| 只换服务端 | `rfrps --mode frp -c frps.toml` | `frpc -c frpc.toml` |
| 两端都用 rfrp 跑 frp 配置 | `rfrps --mode frp -c frps.toml` | `rfrpc --mode frp -c frpc.toml` |

## 最小可用配置示例

模板文件位于 [`docs/examples/frp/`](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/docs/examples/frp)（完整测试步骤见[本机试通指南](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp_zh.md#在一台机器上试通)）：

```toml
# frps.toml
bindAddr = "0.0.0.0"
bindPort = 7000
allowPorts = [{ single = 6000 }]
auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "frp.token"
transport.tls.force = true
transport.tls.certFile = "gateway.crt"
transport.tls.keyFile = "gateway.key"
```

```toml
# frpc.toml
serverAddr = "203.0.113.10"
serverPort = 7000
auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "frp.token"
transport.tls.enable = true
transport.tls.trustedCaFile = "gateway.crt"
transport.tls.serverName = "localhost"  # 本机示例，部署时改用证书上的网关域名

[[proxies]]
name = "web"
type = "tcp"
localIP = "127.0.0.1"
localPort = 8080
remotePort = 6000
```

## 替换前核对重点

- **默认强制 TLS**：`rfrps --mode frp` 默认要求 TLS（请确认旧 `frpc` 未设 `transport.tls.enable = false`）；`rfrpc` 需配 `trustedCaFile` 或 `useSystemCa = true` 才会验证网关身份。
- **更严格的安全校验**：`rfrpc` 拒绝 OIDC `insecureSkipVerify = true`；Web 面板监听非 `127.0.0.1` 地址时必须配 TLS 与登录密码；`rfrpc st` 无需开 Web 端口即可通过本机 IPC 查询状态。
- **按场景查阅示例**：[TCP / HTTP / HTTPS / UDP / STCP / XTCP 与插件示例](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp-examples_zh.md) · [模板、连接池、负载均衡与监控设置](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp-settings_zh.md)。

## 继续沿用现有配置

不便改动启动参数时，可使用轻量的包装文件 `launch.toml`（直接运行 `rfrpc -c launch.toml`）：

```toml
schema_version = 1
mode = "frp"

[compat]
target = "0.72.0"
config_file = "frpc.toml"
```

切回官方 `frpc` / `frps` 前，可运行 `rfrpc --mode frp verify --upstream -c frpc.toml` 检查是否混入了 `rfrp*` 扩展字段。

### 兼容模式的动态映射

在 `frpc.toml` 顶层配置 `store.path = "frpc.store"` 并开启客户端 `webServer`，即可保留 frp 原有的 Store 文件格式与 `/api/store/*` 接口（请确保目录可写，并与原生模式的 `store_file` 分开存放）。

给 Web API 配置身份验证。查询和新增使用 `GET`、`POST` 请求集合路径 `/api/store/proxies` 或 `/api/store/visitors`。更新和删除使用 `PUT`、`DELETE` 请求带名称的路径，例如 `/api/store/proxies/web` 或 `/api/store/visitors/laptop`。`POST` 和 `PUT` 需发送 JSON。参见 [Store 接口说明](https://github.com/HuChengSheng/rfrp/blob/main/docs/frp-settings_zh.md#store)。

---

**下一步**：[58 项功能兼容对照表](https://github.com/HuChengSheng/rfrp/wiki/兼容性对照表)
