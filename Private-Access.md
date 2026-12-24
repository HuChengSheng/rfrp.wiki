[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **Private services and virtual networks** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/私有访问)

Grant specific peers access to internal services **without opening any public service port on the gateway**: choose **`ptcp` / `pudp`** for individual services, or **`vnet`** for a virtual IP link between two Linux hosts.

## 1. Private TCP & UDP (`ptcp` / `pudp`)

Full templates live in [`docs/examples/private/`](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/docs/examples/private). Configure two named accounts (e.g., `studio` and `laptop`) on the gateway:

```toml
# 1. Gateway rfrps.toml: authorize which account may reach the service
[[private_services]]
provider = "studio"
service = "web"
type = "ptcp"
allow = ["laptop"]

```

```toml
# 2. Provider rfrpc.toml (studio): publish without a public port
[[services]]
name = "web"
type = "ptcp"
target = "127.0.0.1:8080"

```

```toml
# 3. Access rfrpc.toml (laptop): bind a local loopback listener
[[access]]
type = "ptcp"
provider = "studio"
service = "web"
bind = "127.0.0.1:16000"
```

Callers on `laptop` dial `http://127.0.0.1:16000/` to reach `studio`'s local `8080` service.

For UDP, change all three `type` values to `"pudp"` and use a UDP backend. For example, for a local DNS resolver on the provider, set `target = "127.0.0.1:53"` and run `dig @127.0.0.1 -p 16000 example.com` on the access client. PUDP is relay-only. Omit `direct` and `path`.

## 2. Optional direct links for PTCP and VNET only

The gateway relays traffic by default. To try a direct link first and fall back to relay, configure all three peers as follows.
1. Add top-level `direct_ports = [7444, 7445]` (open both UDP ports) and `direct = true` on the gateway `[[private_services]]` rule.
2. Add `direct = true` on the provider `[[services]]` entry.
3. Keep `path = "auto"` on the access client (or set `"direct"` / `"relay"`), and check `last_path` in `rfrpc info -j`.

## 3. Virtual network VNET (Linux TUN)

Requires `/dev/net/tun` and `NET_ADMIN` on Linux clients (see [`docs/examples/vnet/`](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/docs/examples/vnet) and [Virtual network](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#virtual-network)):

- **Gateway**: `[[private_services]]` with `type = "vnet"` and a single peer in `allow`.
- **Provider**: `[vnet]` with `address = "10.223.189.1/24"`, and `[[services]]` with `type = "vnet"` + `peer = "10.223.189.2"`.
- **Access client**: `[vnet]` with `address = "10.223.189.2/24"`, and `[[access]]` with `type = "vnet"`, `provider`, `service`, and `peer = "10.223.189.1"`.

> Hot-reload gateway allowlists via `rfrps reload private`, or access listeners via [`rfrpc reload`](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#reload-private-access-listeners). For SSH-provided private services, see [Shared routes and private access over SSH](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#shared-routes-and-private-access-over-ssh).
