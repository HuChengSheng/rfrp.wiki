[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **SSH reverse forwarding** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/SSH反向转发)

When you cannot install `rfrpc` on a private host, enable `[ssh]` in `rfrps.toml` so standard OpenSSH clients can publish reverse TCP mappings via `ssh -R` (public-key auth only; shell, exec, SFTP, and passwords are disabled—templates in [`docs/examples/ssh/`](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/docs/examples/ssh)).

## 1. Configure the gateway

Generate an unencrypted host key (`ssh-keygen -t ed25519 -N '' -f gateway_ssh_key`) and save the client's `.pub` key:

```toml
# Append to rfrps.toml
[ssh]
listen = "0.0.0.0:2222"
host_key_file = "gateway_ssh_key"

[[ssh.users]]
name = "studio"
public_key_file = "studio.pub"
bind = "0.0.0.0"            # Defaults to "127.0.0.1"; match top-level proxy_bind for public listeners
ports = [6000]              # Dedicated TCP ports this SSH user may request
```

## 2. Connect with standard `ssh -R`

Verify the gateway host fingerprint via `rfrps ssh`, add it to `known_hosts`, and run on the private machine:

```sh
ssh -NT -i ./studio -p 2222 -o IdentitiesOnly=yes \
  -o UserKnownHostsFile=./known_hosts -o StrictHostKeyChecking=yes \
  -o ExitOnForwardFailure=yes \
  -R 0.0.0.0:6000:127.0.0.1:8080 studio@203.0.113.10
```

(If `bind = "127.0.0.1"`, use `-R 6000:127.0.0.1:8080`; use `-R 0:127.0.0.1:8080` to pick the first free port in `ports`.)

## 3. Shared routes & private services over SSH

Map names to virtual `-R` numbers under `[ssh.users.services]` (e.g., `site = 10080`, which does not open port `10080` publicly), then route `ssh -R 10080:127.0.0.1:8080` through `[[routes]]` (HTTP/HTTPS/TCPMUX) or `[[private_services]]` (`provider = "ssh:studio"`, relay-only—[direct PTCP](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#optional-direct-private-tcp) requires `rfrpc`). Full field list: [SSH settings](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#ssh-settings).
