[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Operate › **CLI, dashboard and monitoring** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/运行与监控)

[Trace a request through the gateway](#trace-a-request-through-the-gateway) · [Use the dashboard](#use-the-dashboard) · [Query the read-only API](#query-the-read-only-api) · [Collect Prometheus metrics](#collect-prometheus-metrics) · [Drain before maintenance](#drain-before-maintenance)

## Trace a request through the gateway

Run `rfrps` commands on the gateway as the OS user running the service. These local queries work with the dashboard disabled. In the [Compose demo](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/docker/compose.yaml) prefix a gateway command with `docker compose exec gateway` and a client command with `docker compose exec client`.

```sh
rfrps status
rfrps client
rfrps proxy -p 6000
rfrps conn -p 6000 -j
rfrps ev -j
```

1. `status` shows uptime and current counts. `client` shows who is connected. Use `rfrps info -j` to check effective settings and loaded certificates.

2. `proxy -p 6000` tells you which mapping owns the port. Keep a request open while checking `conn`. An empty table is normal after a short HTTP exchange.

3. Check `ev` for recent logins, registrations, withdrawals and disconnects. When a name reappears after a reconnect, compare session and mapping IDs.

### Short commands and JSON

`rfrps conn` and `rfrps get connections` select the same resource. Use `-j` or `-o json` for scripts. Gateway CLI JSON puts the result under `data`. Run `rfrps help get connections` or `rfrps help ts` for filters.

| Command | What to look for |
|---|---|
| `rfrps ts` | Actual transport, TLS, multiplexing and wire format for each session. |
| `rfrps hb` | Ping and Pong counts, age of the last control message and time left before a read timeout. The remaining budget does not measure round-trip latency. |
| `rfrps pool -d` | Requested and idle standby connections. |
| `rfrps pool -w` | Waiting, fulfilled, timed-out, cancelled and backend-failed work requests. Warm pool hits skip this queue. |
| `rfrps quota` | Native sessions and per-client service usage. Suspended mappings still consume a slot. |
| `rfrps udp 6000 -j` | Active sources, packet size, expirations and dropped datagrams. |
| `rfrps cert -j` | Loaded certificates and expiry dates. |

For a named account, substitute the actual name for `office`. An account can have multiple client instances. Per-session counters reset when a client reconnects.

```sh
rfrps usr office
rfrps client -u office
rfrps proxy -u office --comp
rfrps conn -u office -j
rfrps ev -u office
```

### Check the client

Use the same configuration path and OS user as the running client. `rfrpc st` lists mapping names. The manual example uses `web`. A shortcut such as `-m 6000:8080` generates `tcp-6000` unless you give it a name.

```sh
rfrpc st -c rfrpc.toml
rfrpc info -c rfrpc.toml -j
rfrpc -c rfrpc.toml st -n web -j
rfrpc st web -H -j -c rfrpc.toml
```

Use `-H` for gateway route health. On the gateway, compare `rfrps client --comp` with `rfrps conn --comp` to distinguish the mapping’s current policy from the policy on an existing connection. `compression_enabled` means compression is allowed. Small or incompressible payloads may still be sent unchanged.

## Use the dashboard

Automatic setup enables [the local console](http://127.0.0.1:7500/) with an `admin` login. Enter the dashboard password. The Connection Key is reserved for the tunnel. A hand-written file without `[web]` leaves the listener off. To enable a local console on such a gateway, add the table below, choose a unique password, verify the file and restart.

```toml
[web]
enabled = true
listen = "127.0.0.1:7500"
user = "admin"
# Replace before use. Keep this file private.
password = "REPLACE_WITH_A_UNIQUE_DASHBOARD_PASSWORD"
session_minutes = 720
```

Keep an existing `password_hash` if the gateway generated one. Never combine it with `password`. Non-loopback listeners require HTTPS with a certificate and private key plus dashboard credentials. The Web TLS settings are separate from the client tunnel.

- Follow **Clients → Mappings → Connections** to inspect a live flow. Dashboard and Monitoring refresh every five seconds when visible. Refresh other pages on demand.

- **Port traffic** counts both live and closed connections by protocol and gateway port since startup. Reusing a port adds to that total. Direct peer traffic bypasses the gateway. The gateway retains up to 1,024 closed connection summaries for 15 minutes.

- Select the version badge to view release details. Green means current, amber means a newer stable version in the same major series is available, and gray means the check could not confirm the latest version.

![Port traffic in the gateway console](https://raw.githubusercontent.com/wiki/HuChengSheng/rfrp/images/traffic.png)

## Query the read-only API

On a native gateway with Web management enabled, run these requests on the gateway host. `curl -u admin` prompts for the dashboard password each time. Substitute your username and use a trusted HTTPS URL when connecting remotely.

```sh
base=http://127.0.0.1:7500/api/rfrp/v1
curl -fsS -u admin "$base/clients"
curl -fsS -u admin "$base/mappings?port=6000"
curl -fsS -u admin "$base/connections?port=6000"
curl -fsS -u admin "$base/events"
```

The v1 API returns `items` directly. When `next_after` has a value, pass it as `after` in the next request and retain the same filters. The v1 client list includes `native_sessions_used`, `native_session_limit` and `service_limit`. A missing field in an older response means the limit is unknown. The v2 API uses a separate cursor format.

## Collect Prometheus metrics

Add a separate listener to `rfrps.toml`, verify and restart. This works without the dashboard. Use 9091 if Prometheus already occupies 9090.

```toml
[metrics]
enabled = true
# Use a free loopback port. Prometheus itself often listens on 9090.
listen = "127.0.0.1:9091"
```

```sh
curl -fsS http://127.0.0.1:9091/healthz
curl -fsS http://127.0.0.1:9091/metrics
```

A successful health check has an empty body. `/metrics` returns text. Both are anonymous and restricted to loopback. Run Prometheus in the same network namespace. In Compose, a trusted collector can use `network_mode: "service:gateway"`. Do not publish the metrics port.

Add the job to your existing Prometheus `scrape_configs` list.

```yaml
scrape_configs:
  - job_name: rfrps
    static_configs:
      - targets: ["127.0.0.1:9091"]
```

Use `rfrp_native_sessions` and `rfrp_native_pending_work_requests` to watch demand. Compare `rfrp_native_mappings` and `rfrp_native_connections` by `type`. The payload and framed byte counters, `rfrp_native_payload_bytes_total` and `rfrp_native_framed_bytes_total`, cover completed transfers by direction. They reset on gateway restart. Use the dashboard for port-level detail.

## Drain before maintenance

For an immediate maintenance window, `rfrpc stop --grace 30s` stops new work, waits up to 30 seconds and exits. To inspect in-progress work first, use these commands on the private host.

```sh
rfrpc drain -c rfrpc.toml
rfrpc info -c rfrpc.toml -j
rfrpc stop -c rfrpc.toml --grace 30s
```

Inspect `phase` and `drain_streams`. Existing TCP streams can finish. UDP associations and idle work connections do not extend the deadline. Draining disables reconnects, reloads and Store writes. Restart the client to resume service. Check the restart policy before stopping a supervised service.

---

**Related guides**　[Live configuration changes](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes) · [Troubleshooting](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting) · [Deployment security checklist](https://github.com/HuChengSheng/rfrp/wiki/Security)
