[首页](https://github.com/HuChengSheng/rfrp/wiki/中文首页) › 接入 › **SSH 反向转发** · [English](https://github.com/HuChengSheng/rfrp/wiki/SSH)

[先试独占端口](#先试独占端口) · [共享 HTTP 入口，同时提供私有服务](#共享-http-入口同时提供私有服务) · [查看连接与分机部署](#查看连接与分机部署)

通过原生 rfrp v0.2.0 网关，可以用 OpenSSH 发布 TCP 服务。提供服务的机器只需要 `ssh` 和私钥。使用私有服务时，访问端仍通过 `rfrpc` 向网关认证。

| 使用方式 | SSH 请求 | 访问位置 |
|---|---|---|
| 独占一个端口 | `-R 6000:127.0.0.1:8080` | 网关 TCP 6000 |
| 在共享端口上提供 HTTP 站点 | `-R 10080:127.0.0.1:8080` | 网关 TCP 18080，请求携带匹配的 Host 头 |
| 只开放给指定隧道账户 | `-R 10600:127.0.0.1:9000` | 访问端本机的回环端口 16000 |

第一行的 6000 是实际端口。后两行中的 `10080` 和 `10600` 是网关分配的服务编号，不会为这两个编号额外开启监听。

## 先试独占端口

在一台机器上新建并进入私有目录，将 [gateway.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/ssh/gateway.toml) 放入其中。示例的原生入口 7443、SSH 入口 2222 和映射端口都只监听回环地址。原生连接密钥与两套 SSH 密钥分别管理。

```sh
umask 077
set -C
openssl rand -base64 32 > connection.key
# Disposable keys for a single-host lab.
ssh-keygen -q -t ed25519 -N '' -f gateway_ssh_key
ssh-keygen -q -t ed25519 -N '' -f studio
printf '[127.0.0.1]:2222 %s\n' "$(cat gateway_ssh_key.pub)" > known_hosts
mkdir public private
printf 'shared site\n' > public/index.html
printf 'private site\n' > private/index.html
rfrps verify -c gateway.toml
rfrps -c gateway.toml
```

在第二个终端中进入同一目录，启动后端，只公开站点文件。

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

在第三个终端使用 SSH 用户 `studio` 连接网关，并保持进程运行。

```sh
ssh -NT -p 2222 -i ./studio -o IdentitiesOnly=yes \
  -o UserKnownHostsFile=./known_hosts -o StrictHostKeyChecking=yes \
  -o ExitOnForwardFailure=yes \
  -R 6000:127.0.0.1:8080 studio@127.0.0.1
```

执行 `curl --noproxy '*' -fsS http://127.0.0.1:6000/`，应看到 `shared site`。连接本机 8080 端口的是 SSH 客户端。`ExitOnForwardFailure` 能发现网关拒绝转发请求，后端是否可用还需发送实际请求确认。

示例在 `[[ssh.users]]` 下给 `studio` 分配了 6000 和 6001。用户离线时这些端口仍然保留，授权独立于原生账户的 `auth.allow_ports`。把 SSH 请求中的 6000 改为 0，网关将从该用户的端口列表中选择一个可用端口。实际编号可查看 OpenSSH 输出。

## 共享 HTTP 入口，同时提供私有服务

按 Ctrl+C 停止 SSH 客户端和网关，保留 8080 后端、密钥及 `known_hosts`。将 [routes.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/ssh/routes.toml) 和 [access.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/ssh/access.toml) 放到同一目录。此次网关改用 `routes.toml`，不再加载 `gateway.toml`。

```sh
umask 077
set -C
openssl rand -base64 32 > laptop.key
rfrps verify -c routes.toml
rfrpc verify -c access.toml
rfrps -c routes.toml
```

另开一个终端启动私有后端。

```sh
python3 -m http.server 9000 --bind 127.0.0.1 --directory private
```

本次 SSH 会话提供两个具名服务，编号来自 `[ssh.users.services]`。HTTP 路由选择提供端 `ssh:studio` 的 `site` 服务。私有规则只允许账户 `laptop` 请求 `private` 服务。

```sh
ssh -NT -p 2222 -i ./studio -o IdentitiesOnly=yes \
  -o UserKnownHostsFile=./known_hosts -o StrictHostKeyChecking=yes \
  -o ExitOnForwardFailure=yes \
  -R 10080:127.0.0.1:8080 -R 10600:127.0.0.1:9000 studio@127.0.0.1
```

在另一个终端启动 `rfrpc -c access.toml`。连接成功后分别发送请求。

```sh
# Public HTTP route, restricted to gateway loopback in this lab.
curl --noproxy '*' -fsS -H 'Host: site.example.test' http://127.0.0.1:18080/
# Local PTCP listener on the authorized laptop.
curl --noproxy '*' -fsS http://127.0.0.1:16000/
```

第一条应返回 `shared site`，第二条应返回 `private site`。私有服务不占用网关公开业务端口。访问端的其他本地进程也能使用回环入口，请保留应用自身的认证。

同一配置还定义了两条路由。18443 端口根据 SNI `secure.example.test` 透传 HTTPS，18081 端口接收目标为 `shell.example.test:22` 的 HTTP CONNECT 请求。只在确实需要提供对应服务时，才增加 `-R 10443:127.0.0.1:8443` 或 `-R 10022:127.0.0.1:22`。透传 HTTPS 由后端提供证书。

## 查看连接与分机部署

```sh
ssh-keygen -lf gateway_ssh_key.pub
rfrps ssh
rfrps ts -T ssh
rfrps proxy -u studio
rfrps ev -T ssh
rfrpc info -c access.toml
```

- 核对主机密钥指纹。分机部署时各自在本机生成私钥。网关只需接收 `studio.pub`，SSH 客户端只需接收并验证网关主机公钥。`laptop.key` 仅提供给网关和访问端。
- 将 `ssh.listen` 改成可达地址，同时修改 SSH 目标和 `known_hosts`。远程访问端还需要可达的原生 `listen` 地址，并修改 `access.toml` 中的 `server`。如需将业务端口开放到回环地址以外，再单独核对 `proxy_bind`、SSH 用户的 `bind` 和防火墙规则。
- 原生 SSH 入口只接受公钥认证和 TCP 反向转发。禁用 Shell 命令、SFTP、密码登录和本地转发。省略 `[ssh]` 即可关闭该入口。修改 SSH 配置或密钥文件后需要重启网关。
- SSH 提供端使用 PTCP 时，`path = "auto"` 会直接中转，并记录 `ssh_relay_only`。也可显式选择 `relay`。标准 OpenSSH 无法参与原生直连协商，所以客户端会拒绝 `direct`。访问端的 TLS 1.3 与提供端的 SSH 都在网关终止。需要对网关隐藏业务内容时，请在应用层另行加密。

详见[原生 SSH 配置项](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration_zh.md#ssh-配置项)和[私有 TCP 直连选项](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration_zh.md#可选的私有-tcp-直连)。[frp 兼容模式](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/frp_zh.md)采用另一套 SSH 命令语法。

---

**相关指南**　[私有服务与虚拟网络](https://github.com/HuChengSheng/rfrp/wiki/私有访问) · [认证、授权与 TLS](https://github.com/HuChengSheng/rfrp/wiki/认证与授权) · [安全部署检查清单](https://github.com/HuChengSheng/rfrp/wiki/安全部署)
