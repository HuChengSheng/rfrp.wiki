[首页](https://github.com/HuChengSheng/rfrp/wiki/中文首页) › 接入 › **SSH 反向转发** · [English](https://github.com/HuChengSheng/rfrp/wiki/SSH)

内网主机不便安装 `rfrpc` 时，可在 `rfrps.toml` 开启 `[ssh]`，直接用系统自带的 OpenSSH `ssh -R` 建立反向 TCP 隧道（仅支持公钥认证，禁止 Shell、命令执行、SFTP 与密码登录；完整模板见 [`docs/examples/ssh/`](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/docs/examples/ssh)）。

## 1. 网关配置与启动

生成无口令网关主机密钥（`ssh-keygen -t ed25519 -N '' -f gateway_ssh_key`）并保存客户端公钥 `studio.pub`：

```toml
# rfrps.toml 追加
[ssh]
listen = "0.0.0.0:2222"
host_key_file = "gateway_ssh_key"

[[ssh.users]]
name = "studio"
public_key_file = "studio.pub"
bind = "0.0.0.0"            # 默认 "127.0.0.1"；对外开放时需与网关顶层 proxy_bind 一致
ports = [6000]              # 允许通过 -R 申请的独占 TCP 端口
```

## 2. 客户端用标准 `ssh -R` 接入

先用 `rfrps ssh` 核对网关主机指纹并写入 `known_hosts`，再在内网机器执行：

```sh
ssh -NT -i ./studio -p 2222 -o IdentitiesOnly=yes \
  -o UserKnownHostsFile=./known_hosts -o StrictHostKeyChecking=yes \
  -o ExitOnForwardFailure=yes \
  -R 0.0.0.0:6000:127.0.0.1:8080 studio@203.0.113.10
```

（若 `bind = "127.0.0.1"`，将 `-R` 参数写为 `-R 6000:127.0.0.1:8080`；填 `-R 0:127.0.0.1:8080` 可从 `ports` 列表自动分配空闲端口。）

## 3. 接入域名路由或私有服务

在 `[ssh.users.services]` 中把服务名绑定到虚拟编号（如 `site = 10080`，编号本身不对外监听端口），即可让 `ssh -R 10080:127.0.0.1:8080` 接入网关的 `[[routes]]`（HTTP/HTTPS/TCPMUX）或 `[[private_services]]`（`provider = "ssh:studio"`，纯中转模式，不支持[点对点直连](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration_zh.md#可选的私有-tcp-直连)）。全部字段详见 [`[ssh]` 配置项](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration_zh.md#ssh-配置项)。
