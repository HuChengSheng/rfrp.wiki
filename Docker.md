[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Start › **Docker and Compose** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/容器部署)

Multi-arch images (`amd64`, `arm64`, `arm/v7`, `riscv64`, running as UID **`65532:65532`** in `/etc/rfrp`):
- **Gateway**: [`huchengsheng/rfrps:0.3.1`](https://hub.docker.com/r/huchengsheng/rfrps) (or `ghcr.io/huchengsheng/rfrps:0.3.1`)
- **Client**: [`huchengsheng/rfrpc:0.3.1`](https://hub.docker.com/r/huchengsheng/rfrpc) (or `ghcr.io/huchengsheng/rfrpc:0.3.1`)

## 1. Single-host Compose demo

Generates a disposable shared key and exposes a sample HTTP app on `127.0.0.1:6000`:

```sh
mkdir rfrp-demo && cd rfrp-demo
base=https://raw.githubusercontent.com/HuChengSheng/rfrp/v0.3.1/docs/examples/docker
curl -fsSLO "$base/compose.yaml"
curl -fsSLO "$base/rfrps.toml"
curl -fsSLO "$base/rfrpc.toml"

docker compose up -d
curl --retry 10 --retry-delay 1 --retry-connrefused -fsS http://127.0.0.1:6000/
docker compose down
```

## 2. Two-host deployment

### Gateway (public server)

```sh
umask 077
mkdir -m 700 rfrp-gateway && cd rfrp-gateway || exit 1
base=https://raw.githubusercontent.com/HuChengSheng/rfrp/v0.3.1/docs/examples/docker
curl -fsSLo compose.yaml "$base/compose.gateway.yaml"
curl -fsSLO "$base/rfrps.toml"
openssl rand -base64 32 > connection.key   # Copy securely to the client host

sudo install -d -m 0700 -o 65532 -g 65532 gateway
sudo install -m 0600 -o 65532 -g 65532 rfrps.toml connection.key gateway/
docker compose up -d
```

The template publishes the application only on `127.0.0.1:6000` on the gateway host. Secure the application before changing the port binding in `compose.yaml` for public access.

### Client (private host)

Download [compose.client.yaml](https://raw.githubusercontent.com/HuChengSheng/rfrp/v0.3.1/docs/examples/docker/compose.client.yaml) (as `compose.yaml`) and [rfrpc.toml](https://raw.githubusercontent.com/HuChengSheng/rfrp/v0.3.1/docs/examples/docker/rfrpc.toml), copy `connection.key` into the folder, and set `server = "203.0.113.10:7443"` plus `target` in `rfrpc.toml`:

When replacing the demo backend, remove both the `origin` service and `depends_on: [origin]` under `client`, or point the dependency to its replacement in the same Compose project. Container names resolve only on a shared network.

| Backend location | `target` value |
|---|---|
| Another container on the same Docker network | `"app:8080"` |
| Another machine on the LAN | `"192.168.1.50:8080"` |
| The Docker host itself | `"host.docker.internal:8080"` (on Linux add `extra_hosts: ["host.docker.internal:host-gateway"]`) |

```sh
sudo install -d -m 0700 -o 65532 -g 65532 client
sudo install -m 0600 -o 65532 -g 65532 rfrpc.toml connection.key client/
docker compose config --quiet && docker compose up -d
```

## 3. Useful tips

- **Zero-config gateway**: `docker run -d --name rfrps -v rfrps-state:/etc/rfrp -p 7443:7443/tcp -p 6000:6000/tcp huchengsheng/rfrps:0.3.1`, then read `docker exec rfrps cat /etc/rfrp/.rfrps-bootstrap`. Remove the temporary file after securely saving the credentials.
- **UDP & QUIC**: Publish `-p 6000:6000/udp` for UDP services; publish `-p 7443:7443/udp` when switching the tunnel to QUIC.
- **Persistent CLI Store**: Mount the client folder read-write for UID `65532` and set `local_reload = true`, `dynamic_services = true`, and `store_file = "routes.store"`. Grant and publish port `6001` before mapping it. Use `origin:8080` only with the demo backend.

---

**Full details**: [Docker deployment guide](https://github.com/HuChengSheng/rfrp/blob/main/docs/docker.md) · [Troubleshooting](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting)
