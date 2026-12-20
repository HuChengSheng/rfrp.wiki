[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **TCP and UDP mappings** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/端口映射)

[Trace the ports](#trace-the-ports) · [Check TCP and UDP separately](#check-tcp-and-udp-separately) · [Move to separate hosts](#move-to-separate-hosts) · [Request a range or a free port](#request-a-range-or-a-free-port) · [Control bandwidth and preserve visitor addresses](#control-bandwidth-and-preserve-visitor-addresses)

Expose an HTTP application and a UDP echo service on the same gateway port. This single-host exercise uses native mode in v0.2.0. It keeps both services on loopback until you choose to expose them.

## Trace the ports

| Where | Address | Purpose |
|---|---|---|
| Gateway | TCP 7443 | The client connects here. Keep this separate from application ports. |
| Gateway | TCP and UDP 6000 | Visitors connect here. Each protocol has its own listener. |
| Client host | TCP and UDP 8080 | The client reaches the application and echo service here. |

Save [rfrps.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrps.toml) and [rfrpc.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrpc.toml) in a new private directory. Use a POSIX shell with both programs on `PATH`, Python 3 and OpenSSL. Generate one shared key in that directory.

```sh
umask 077
set -C
openssl rand -base64 32 > connection.key
```

The gateway example already grants port 6000 in `[auth]` and binds application listeners to `127.0.0.1`. On the client replace the existing `[[services]]` block with the following TCP mapping. `port = 6000` and `listen = ":6000"` are alternatives. Keep only one.

```toml
# rfrpc.toml — replace the sample web service.
[[services]]
name = "web"
type = "tcp"
port = 6000
target = "127.0.0.1:8080"
```

Append a second table to the client. Forwarding UDP does not require changing the tunnel to QUIC.

```toml
# rfrpc.toml — append after the TCP service.
[[services]]
name = "echo"
type = "udp"
port = 6000
target = "127.0.0.1:8080"
```

## Check TCP and UDP separately

Use the same directory in each terminal. If an HTTP service already listens on 8080, skip the Python HTTP server and expect your own application's response. Never serve the directory containing the key.

```sh
rfrps verify -c rfrps.toml
rfrpc verify -c rfrpc.toml

# Run each long-running command in its own terminal.
mkdir public
printf 'Hello through rfrp\n' > public/index.html
python3 -m http.server 8080 --bind 127.0.0.1 --directory public

rfrps -c rfrps.toml

rfrpc -c rfrpc.toml
```

After registration, run these checks in another terminal. Both mappings should appear, and the HTTP request should return `Hello through rfrp`.

```sh
rfrpc st
rfrps proxies -p 6000
curl --noproxy '*' -fsS http://127.0.0.1:6000/
```

To test UDP, run the first block on the client host, then the second on the gateway. Keep both tunnel processes running. Expect `UDP OK`.

```sh
# Provider terminal. Listen once for up to one minute.
python3 - <<'PY'
import socket
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
    s.bind(("127.0.0.1", 8080))
    s.settimeout(60)
    data, peer = s.recvfrom(65535)
    s.sendto(data, peer)
PY
```

```sh
# Gateway terminal. Check the full datagram.
python3 - <<'PY'
import socket
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
    s.settimeout(5)
    s.connect(("127.0.0.1", 6000))
    s.send(b"hello udp")
    if s.recv(65535) != b"hello udp":
        raise SystemExit("Unexpected reply")
    print("UDP OK")
PY
```

A UDP mapping keeps an association per source IP and port for 30 seconds of inactivity. The tunnel preserves empty datagrams. The payload limit is 65,507 bytes. When packets go missing, inspect `rfrps udp -j` for `udp.dropped_packets`. A selected UDP backend alone cannot confirm delivery.

## Move to separate hosts

- On the gateway change the top-level `listen` to an address reachable from the client. Set `proxy_bind` to the interface intended for visitors. Limit access with a firewall and the application's own authentication.
- Give the client the same key securely. Change its top-level `server` to the gateway address and port. Set `target` to the backend **as seen from rfrpc**. In a container, loopback belongs to that container.
- For the default tunnel, permit TCP 7443. In Docker publish `6000/tcp` and `6000/udp` separately on the gateway. The backend does not need its own public port.

## Request a range or a free port

For three consecutive TCP mappings, change the gateway's existing `auth.allow_ports` to `["6000-6002"]`. If using a named account, its own policy must allow these ports too. Replace the two client services above and restart both peers after verification.

```toml
# rfrpc.toml — replace the sample services with this block.
[[services]]
name = "worker"
port = 6000
count = 3
target = "127.0.0.1:8000"
```

`rfrpc st` should show `worker-6000`, `worker-6001` and `worker-6002`, targeting 8000 through 8002. Each entry needs a matching backend. Use a fixed nonzero port and a plain `host:port` target. A client can register up to 64 services after expansion.

For one temporary mapping, **remove `count`** and set `port = 0`. Read the assigned port in `rfrpc st` after registration. The gateway chooses from the allowed range. A preview reserves nothing and a later login can receive a different port. Publish the range in Docker if visitors need to reach it.

## Control bandwidth and preserve visitor addresses

To limit just `web`, put `bandwidth_limit = "2 MiB/s"` inside its client service. To limit the aggregate across clients and protocols, append this table to the gateway. Restart the affected process after changing an existing limit.

```toml
# rfrps.toml — append one shared budget for this port number.
[[port_limits]]
port = 6000
bandwidth_limit = "8 MiB/s"
```

Both directions consume the same budget before compression. TCP waits for credit. UDP drops a whole datagram when credit is insufficient. The gateway budget covers both protocols on 6000 and does not grant the port. Check `rfrpc info -j` and `rfrps info -j` for configured rates and `rfrps proxies -t udp -j` for `udp.rate_limited_packets`.

Only enable `proxy_protocol` inside a client service if the backend expects it. Restart the client. TCP accepts `"v1"` or `"v2"` and sends the header once before application bytes, including before a TLS handshake. UDP supports `"v2"` only and sends the header on every datagram. The header counts toward the size limit. Leave this option off for the demos above. For shared HTTP routes use the gateway's rebuilt forwarding headers.

See the [service fields and UDP queue limits](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#services) and [Docker setup](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/docker.md).

---

**Related guides**　[Web routing and load balancing](https://github.com/HuChengSheng/rfrp/wiki/Web-Routing) · [Private services and virtual networks](https://github.com/HuChengSheng/rfrp/wiki/Private-Access) · [Transports and compression](https://github.com/HuChengSheng/rfrp/wiki/Transports)
