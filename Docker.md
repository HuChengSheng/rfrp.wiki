[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Start › **Docker and Compose** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/容器部署)

[Choose a topology](#choose-a-topology) · [Run on one machine](#run-on-one-machine) · [Deploy on two hosts](#deploy-on-two-hosts) · [Add a UDP port](#add-a-udp-port) · [Persist a second mapping](#persist-a-second-mapping) · [Mounts, shutdown and updates](#mounts-shutdown-and-updates)

## Choose a topology

Use Linux containers and `docker compose`. The release templates pin `huchengsheng/rfrps:0.2.0` for the gateway and `huchengsheng/rfrpc:0.2.0` for the private host. Compose pulls these images automatically.

- **Single host** gives you a ready-to-use HTTP backend and a loopback-only test port.

- **Two hosts** puts the gateway at the network edge and the client beside the application. Only the gateway needs an inbound tunnel port.

If you prefer GHCR, set these optional overrides in the shell before running Compose. `RFRPS_IMAGE` also selects the one-time key generator. Check your shell and `.env` for old overrides when changing versions.

```sh
export RFRPS_IMAGE=ghcr.io/huchengsheng/rfrps:0.2.0
export RFRPC_IMAGE=ghcr.io/huchengsheng/rfrpc:0.2.0
```

## Run on one machine

The [demo](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/docker/compose.yaml) places the BusyBox HTTP server and gateway on separate networks. The client joins both networks. Requests arriving at `127.0.0.1:6000` must traverse the encrypted tunnel to reach the application. The demo leaves the dashboard disabled.

```text
127.0.0.1:6000 → gateway:6000 ⇄ TLS 1.3 ⇄ client → origin:8080
                           gateway:7443 ← client
```

```sh
mkdir rfrp-demo && cd rfrp-demo
base=https://raw.githubusercontent.com/HuChengSheng/rfrp/v0.2.0/docs/examples/docker
curl -fsSLO "$base/compose.yaml"
curl -fsSLO "$base/rfrps.toml"
curl -fsSLO "$base/rfrpc.toml"
# Only the public templates need to be readable by the container user.
chmod 0644 rfrps.toml rfrpc.toml
docker compose config -q
docker compose config --images
docker compose up -d
curl --retry 15 --retry-delay 1 --retry-connrefused -fsS http://127.0.0.1:6000/
docker compose ps -a
docker compose exec gateway rfrps proxies -p 6000
docker compose exec gateway rfrps client --comp
docker compose exec client rfrpc status -c /etc/rfrp/rfrpc.toml
```

| What to check | Expected result |
|---|---|
| `keygen` | Exit code 0. The key is generated once in the `keys` volume. |
| `gateway` | `healthy` confirms the management channel is ready. |
| `client`, `origin` | Both containers are running. Mapping `web` shows `running` and compression `auto`. |
| HTTP request | `Hello through rfrp` confirms the complete application path. |

If host port 6000 is in use, change the Compose entry to `"127.0.0.1:16000:6000/tcp"` and request 16000. The gateway container still needs 6000 in the port policy and in the client mapping.

## Deploy on two hosts

Start in a fresh directory on each Linux machine. The commands assume rootful Docker with standard UID mapping. Images run as **65532:65532**. For rootless Docker or remapped IDs, use the corresponding host owner.

### 1. Prepare the gateway

Allow TCP 7443 from the intended clients. The [gateway template](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/docker/compose.gateway.yaml) exposes TCP 6000 only to local callers, such as a reverse proxy on this host. Create the Connection Key once.

```sh
umask 077
base=https://raw.githubusercontent.com/HuChengSheng/rfrp/v0.2.0/docs/examples/docker
curl -fsSLo compose.yaml "$base/compose.gateway.yaml"
curl -fsSLO "$base/rfrps.toml"
python3 -c "import secrets; open('connection.key', 'x').write(secrets.token_urlsafe(32))"
# Transfer a copy of connection.key securely to the client host.
sudo install -d -m 0700 -o 65532 -g 65532 gateway
sudo install -m 0600 -o 65532 -g 65532 rfrps.toml connection.key gateway/
docker compose config -q
docker compose run --rm --no-deps gateway verify -c /etc/rfrp/rfrps.toml
docker compose up -d
docker compose ps
docker compose exec gateway rfrps status
```

Keep the original `connection.key` protected. Transfer one copy securely to the client host. Never paste its value into Compose YAML or a command argument.

### 2. Connect the private host

Place `connection.key` in the working directory with mode `0600`. Download the [client template](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/docker/compose.client.yaml) and configuration.

```sh
umask 077
base=https://raw.githubusercontent.com/HuChengSheng/rfrp/v0.2.0/docs/examples/docker
curl -fsSLo compose.yaml "$base/compose.client.yaml"
curl -fsSLO "$base/rfrpc.toml"
```

Edit the two existing top-level settings in `rfrpc.toml`. Use your actual gateway address. Keep `target = "origin:8080"` for the first request.

```toml
server = "edge.example.net:7443"
client_id = "office-a"
```

```sh
sudo install -d -m 0700 -o 65532 -g 65532 client
sudo install -m 0600 -o 65532 -g 65532 rfrpc.toml connection.key client/
docker compose config -q
docker compose run --rm --no-deps client verify -c /etc/rfrp/rfrpc.toml
docker compose up -d
docker compose exec client rfrpc status -c /etc/rfrp/rfrpc.toml
```

Run `curl -fsS http://127.0.0.1:6000/` on the **gateway host**. Expect `Hello through rfrp`. Only the installed directories `gateway/` and `client/` are mounted. Reinstall edited files or modify the mounted copies directly.

### 3. Point the client at your app

| Location | Example `target` | Requirement |
|---|---|---|
| Compose service | `app:8080` | Join the same network and use the container port. |
| LAN host | `192.168.1.50:8080` | Permit access from the client container. |
| Docker host | `host.docker.internal:8080` | Bind the app to a reachable interface. On Linux Engine add the name mapping below. |

```yaml
# Merge into the existing client service on Linux.
services:
  client:
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

Inside the client, `127.0.0.1` means the client container itself. Remove the sample `origin` service and its `depends_on` entry when switching to your backend. Run `docker compose up -d --force-recreate client` and repeat the HTTP request.

## Add a UDP port

A TCP publication cannot receive UDP. Add this line to the gateway’s `ports` list to use UDP 6000 alongside TCP 6000. Keep TCP 7443 for the default tunnel.

```yaml
# Only local callers can reach the forwarded UDP port.
- "127.0.0.1:6000:6000/udp"
```

Append this block to the client file. Use a reachable UDP service. The demo HTTP server only accepts TCP.

```toml
[[services]]
name = "telemetry"
type = "udp"
port = 6000
target = "192.168.1.50:5000"
```

Recreate both containers. Send a real datagram and inspect `docker compose exec gateway rfrps udp 6000 -j`. To use QUIC for the tunnel itself, configure `transport.protocol = "quic"` on both peers and publish `7443:7443/udp` on the two-host gateway.

## Persist a second mapping

Uncomment the following lines above `[auth]` in the client file. Edit `rfrpc.toml` in the demo or `client/rfrpc.toml` on the private host.

```toml
local_reload = true
dynamic_services = true
store_file = "routes.store"
```

In the gateway configuration set `allow_ports = ["6000", "6001"]` under `[auth]`. Add `- "127.0.0.1:6001:6001/tcp"` to the gateway’s `ports` list. This test assumes the original `origin` service is running. If you removed it, replace `origin:8080` in both `store add` commands with the backend used in your deployment.

```sh
# Gateway host, then client host. In the demo, run both in the same directory.
docker compose up -d --force-recreate gateway
docker compose up -d --force-recreate client
# On the client, wait until web is running before adding extra.
docker compose exec client rfrpc st web
docker compose exec client rfrpc store add extra 6001:origin:8080 --dry-run
docker compose exec client rfrpc store add extra 6001:origin:8080
docker compose exec client rfrpc store ls -j
docker compose exec client rfrpc st extra
# Check on the gateway host.
curl -fsS http://127.0.0.1:6001/
```

Recreate only the client with `docker compose up -d --no-deps --force-recreate client`. After it reconnects, request both ports again. With the Linux amd64 release images, both returned `Hello through rfrp` before and after recreation. A new Store held one entry at revision 1. Remove it with `docker compose exec client rfrpc store rm extra`.

## Mounts, shutdown and updates

- Static configuration can be read-only. Saving a Store requires write access to its **directory**. Mounting a single Store file interferes with atomic replacement. For a separate writable volume use `client_state:/var/lib/rfrp` and `store_file = "/var/lib/rfrp/routes.store"`.

- Stop the client before the gateway. Back up configuration files and external credentials as well as volumes. The demo saves its Connection Key and optional Store in `keys`. Keep the Compose project name to reuse it. `docker compose down` preserves volumes. Adding `-v` removes them.

- Native v0.1.1 and v0.2.0 cannot share a tunnel. Upgrade both image tags together, remove gateway `transport.compression`, start the gateway first and keep the old configuration and tags until the application check succeeds.

---

**Related guides**　[Configure a gateway and client](https://github.com/HuChengSheng/rfrp/wiki/Configuration) · [Live configuration changes](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes) · [Troubleshooting](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting)
