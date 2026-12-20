[首页](https://github.com/HuChengSheng/rfrp/wiki/中文首页) › 集成 › **对接官方 frp** · [English](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility)

[选择替换方向](#选择替换方向) · [在一台机器上试通](#在一台机器上试通) · [继续沿用现有配置](#继续沿用现有配置) · [按功能查阅](#按功能查阅)

本指南使用 **rfrp v0.2.0** 对接 **官方 frp v0.72.0**。只给 Rust 程序加 `--mode frp`，沿用 frp 配置文件，并保持两端的认证、传输和端口设置一致。frp 默认控制端口为 7000。原生模式默认使用 7443，以及独立的 Connection Key、自动证书和 `[[services]]` 配置。

迁移前先查[兼容性对照表](https://github.com/HuChengSheng/rfrp/wiki/兼容性对照表)，确认用到的代理、认证、插件与平台限制。若两端均使用 rfrp，且不需要沿用 frp 文件，可以直接[使用原生模式](https://github.com/HuChengSheng/rfrp/wiki/快速开始)。

## 选择替换方向

| 计划 | 网关命令 | 客户端命令 |
|---|---|---|
| 只换客户端 | `frps -c frps.toml` | `rfrpc --mode frp -c frpc.toml` |
| 只换网关 | `rfrps --mode frp -c frps.toml` | `frpc -c frpc.toml` |
| 两端都换，沿用 frp 配置 | `rfrps --mode frp -c frps.toml` | `rfrpc --mode frp -c frpc.toml` |

## 在一台机器上试通

准备 OpenSSL 和监听本机 8080 端口的 HTTP 服务。示例将控制端口与映射端口都绑定到回环地址。分机部署时请修改网关的监听地址和客户端的网关地址，换用匹配实际网关名称的证书，并限制访问来源。

将 [frps.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/frp/frps.toml) 和 [frpc.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/frp/frpc.toml) 复制到新建的私有目录，下列命令都在该目录运行。没有现成后端时，可在独立终端运行以下命令，只提供 `public` 子目录中的内容。

```sh
mkdir public
printf 'Hello through frp\n' > public/index.html
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

先在类 Unix 终端生成测试密钥和短期证书。已有部署沿用原有凭据，请勿覆盖。

```sh
umask 077
set -C  # Do not overwrite an existing token.
openssl rand -hex 32 > frp.token
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 7 \
  -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost" \
  -addext "basicConstraints=CA:FALSE" -keyout gateway.key -out gateway.crt
```

### 网关文件 frps.toml

```toml
bindAddr = "127.0.0.1"
bindPort = 7000
proxyBindAddr = "127.0.0.1"
allowPorts = [{ single = 6000 }]
auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "frp.token"
transport.tls.force = true
transport.tls.certFile = "gateway.crt"
transport.tls.keyFile = "gateway.key"
```

### 客户端文件 frpc.toml

```toml
serverAddr = "127.0.0.1"
serverPort = 7000
auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "frp.token"
transport.tls.enable = true
transport.tls.trustedCaFile = "gateway.crt"
transport.tls.serverName = "localhost"
transport.wireProtocol = "v2"

[[proxies]]
name = "web"
type = "tcp"
localIP = "127.0.0.1"
localPort = 8080
remotePort = 6000
```

本地测试让两端从同一目录启动。分机部署时客户端只需要受信任的 CA 或证书、Token 文件以及自身配置。网关私钥只保留在网关。上例选择 v2，接入只支持 v1 的端点时把 `transport.wireProtocol` 改为 `"v1"`。

先校验 Rust 端要加载的配置，再从上表选择一行，先运行网关再运行客户端。

```sh
rfrps --mode frp verify -c frps.toml
rfrpc --mode frp verify -c frpc.toml
```

浏览器或 curl 应该看到 8080 上应用返回的内容。

```sh
curl -fsS http://127.0.0.1:6000/
```

示例后端应返回 `Hello through frp`。使用 rfrpc v0.2.0 且启用本机状态查询时，以下两种写法查询同一条映射。在另一种替换方向上，可在 Rust 网关运行 `rfrps proxy 6000`。

```sh
rfrpc --mode frp -c frpc.toml st -n web -j
rfrpc status --name web --config=frpc.toml --mode=frp -j
```

排查 XTCP 时，可用 `rfrpc -c frpc.toml nathole -l 127.0.0.1:0 discover --help` 离线查看探测选项。实际探测请使用自己的 STUN 服务和能到达该服务的本机地址。`nathole` 命令中的 `-l` 指定探测套接字。

## 继续沿用现有配置

- 原始 frp 配置支持 TOML、YAML、JSON 及旧 INI。可先通过 `rfrpc help migrate` 或 `rfrps help migrate` 查看 INI 转换选项。迁移前在单独目录保留原配置。
- 需要通过 `rfrpc -c launch.toml` 固定兼容版本时，使用下面的包装文件。网关对应将 `config_file` 改成 `frps.toml` 并用 `rfrps -c launch.toml` 启动。文件内引用的相对路径要按实际运行目录核对。
- 沿用 frp 模式的 Token 或 OIDC。连接密钥与 Web 密码分开。服务端的 `transport.tls.force` 只规定必须使用 TLS，客户端仍需明确信任根和名称。
- **OIDC 令牌端点。** rfrpc v0.2.0 拒绝 `auth.oidc.insecureSkipVerify = true`。请移除此项，为 `auth.oidc.tokenEndpointURL` 填写 HTTPS 地址。若身份服务使用私有 CA，请用 `auth.oidc.trustedCaFile` 指向该 CA 的 PEM 文件。网关证书的信任配置独立放在 `transport.tls` 下。修改后执行 `rfrpc --mode frp verify -c frpc.toml` 校验。
- 验收时先测试一条真实业务请求，再检查 `rfrps proxies`、`rfrps conn` 或原有 frp 管理接口。回退时停止替换的进程，确认端口释放，再恢复相应官方程序与原配置。
- 使用 `tokenSource.type = "exec"` 时，在需要执行该命令的 Rust 进程上添加 `--allow-unsafe=TokenSourceExec`，离线校验时也要带上。校验不会执行命令。若客户端启动时仍在等待凭据，按 Ctrl+C 或发送 SIGTERM 可以取消命令。

```toml
# The wrapper schema and the upstream compatibility target have separate versions.
schema_version = 1
mode = "frp"

[compat]
target = "0.72.0"
config_file = "frpc.toml"
```

### 兼容模式的动态映射

在 `frpc.toml` 顶层配置 `store.path = "frpc.store"`，以兼容模式读取 frp 格式的 Store。相对路径基于 `frpc.toml`。使用 `rfrpc --mode frp` 启动时会检查保存位置，写入受限会给出警告，已有的可读取映射仍会加载。请使用[读写目录挂载](https://github.com/HuChengSheng/rfrp/wiki/容器部署)。原生模式的 `store_file` 使用独立格式，请为两种模式指定不同的文件。

要通过兼容模式的 HTTP 管理 API 查看或修改 Store，还需启用客户端管理端口。将以下字段放在首个 `[[proxies]]` 之前，使用独立密码，重启后再查询。仅配置 `store.path` 不会启动管理接口。

```toml
webServer.addr = "127.0.0.1"
webServer.port = 7400
webServer.user = "operator"
webServer.password = "REPLACE_WITH_A_UNIQUE_PASSWORD"
```

## 按功能查阅

| 需求 | 对应的 frp 说明 |
|---|---|
| UDP、HTTP、自定义域名、HTTPS | [UDP 示例](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#forward-dns-query-requests) · [HTTP 示例](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#accessing-internal-web-services-with-custom-domains-in-lan) · [HTTPS](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#enable-https-for-a-local-https-service) |
| 私有服务、访问端和直连 | [STCP](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#expose-your-service-privately) · [XTCP](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#p2p-mode) |
| 认证与传输 | [Token 与 OIDC](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#authenticating-the-client) · [TLS](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#tls) · [QUIC](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#support-quic-protocol) |
| 路由和后端 | [负载均衡](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#load-balancing) · [健康检查](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#service-health-check) · [客户端插件](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#client-plugins) |

随附的上游说明介绍 frp 自身的功能。rfrp 使用自己的控制台和诊断接口，不模拟 Go 运行时。对于实际部署，请核对目标版本、所需插件和平台。

---

**相关指南**　[frp 功能兼容对照表](https://github.com/HuChengSheng/rfrp/wiki/兼容性对照表) · [故障排查](https://github.com/HuChengSheng/rfrp/wiki/故障排查) · [快速开始](https://github.com/HuChengSheng/rfrp/wiki/快速开始)
