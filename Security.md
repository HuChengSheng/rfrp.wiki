[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Operate › **Deployment security checklist** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/安全部署)

Before exposing services to production traffic, review these 6 security boundaries:

1. **Tunnel auth ≠ application auth**: The **Connection Key** authenticates which `rfrpc` clients can register tunnels on `rfrps`—**anyone who can reach a mapped public port can connect to your app**. Protect public applications with their own authentication and HTTPS.
2. **Minimize exposed ports**:
   - Narrow `allow_ports = ["6000"]` under `[auth]` in `rfrps.toml` instead of leaving a wide port range open.
   - Behind a local Nginx / Caddy reverse proxy on the gateway, set `proxy_bind = "127.0.0.1"`.
   - When only authorized devices need access, use [Private services (PTCP/PUDP)](https://github.com/HuChengSheng/rfrp/wiki/Private-Access) so zero public service ports open on the gateway.
3. **One credential per client**: Use [named tunnel accounts](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) to give each machine its own token and allowed ports so individual devices can be revoked live via `rfrps reload users`.
4. **Lock down secret files**: Store keys in `token_file` (`0600` inside a `0700` folder) rather than CLI flags, never place keys inside a static-file `root` directory, and never commit keys to Git.
5. **Keep management listeners private**: Leave `[web]` (`127.0.0.1:7500`) and `[metrics]` (`127.0.0.1:9091`) on loopback (access via SSH port forwarding); binding `[web]` outside loopback requires dedicated HTTPS certificates and strong credentials.
6. **Disable compression on mixed-secret plaintext**: If an unencrypted stream mixes secrets with untrusted user input, set `compression = "off"` on that `[[services]]` entry.

![Auditing active connections and peer addresses in the gateway console](https://raw.githubusercontent.com/wiki/HuChengSheng/rfrp/images/connections.png)

To report a security vulnerability in `rfrp` privately, follow the [security policy](https://github.com/HuChengSheng/rfrp/blob/main/SECURITY.md).
