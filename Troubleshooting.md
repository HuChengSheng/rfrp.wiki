[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Operate › **Troubleshooting** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/故障排查)

When a forwarded service is unreachable, check the chain in four steps: **config validation → local backend reachability → tunnel login → gateway firewall/port binding**.

## 1. Four go-to diagnostic commands

```sh
# 1. Catch syntax, unknown-field, or fragment errors with exact line/column numbers
rfrps verify -c rfrps.toml
rfrpc verify -c rfrpc.toml

# 2. Check client session phase and last_failure code/hint
rfrpc info -c rfrpc.toml -j

# 3. Inspect mapping status, RESET counters, and gateway route health (-H)
rfrpc st -c rfrpc.toml -H

# 4. Inspect registered mappings and recent connect/disconnect events on the gateway
rfrps proxies
rfrps ev
```

## 2. Common symptoms & fixes

| Symptom | What to check |
|---|---|
| Client cannot connect to gateway | Open TCP `7443` in your server firewall/security group (or UDP `7443` for QUIC); run matching **v0.3.1** binaries on both native ends; add `--mode frp` when connecting to official `frps`. |
| Authentication fails (`login_failed`) | Confirm both ends use the same Connection Key (not the dashboard password); for named accounts, match `auth.name` with `[auth.users.<name>]`. |
| Mapping is `suspended` or rejected | Check `allow_ports` under `[auth]` (and per-user `allow_ports`) on the gateway, and ensure no other process holds that port. |
| Mapping is `running` but requests fail | 1) Test reaching `target` directly from `rfrpc`'s network (inside Docker, `127.0.0.1` is the container itself—use `host.docker.internal` for host apps); 2) check `proxy_bind` on `rfrps` and ensure the gateway firewall / Docker `-p` exposes the service port. |
| TCP works, UDP times out | Open `/udp` separately in your firewall and Docker (`-p 6000:6000/udp`); check `rfrps udp 6000 -j` on the gateway for dropped packets. |
| HTTP route returns `404` or `503` | `404` means no `[[routes]]` rule matched `host` + `path`; `503` means the target client is offline or failing its `health_path` probe (`rfrpc st -H`). |
| Docker restart loop (`Permission denied`) | Containers run as UID `65532:65532`—ensure UID `65532` can traverse the mounted folder and read the TOML and key files. |
| Forgot gateway dashboard password | For a generated TOML with `web.password_hash`, run `rfrps admin reset -c rfrps.toml` in the gateway directory. Non-interactive resets write `.rfrps-admin-reset`. Collect the password securely and remove that temporary file. For `web.password`, edit the protected configuration directly. Restart `rfrps` in either case. |
