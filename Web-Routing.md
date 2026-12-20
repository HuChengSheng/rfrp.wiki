[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **Web routing and load balancing** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/网站路由)

[Serve a website by hostname](#serve-a-website-by-hostname) · [Choose where HTTPS terminates](#choose-where-https-terminates) · [Balance TCP connections across two clients](#balance-tcp-connections-across-two-clients) · [Share TCP by CONNECT destination](#share-tcp-by-connect-destination)

A gateway route selects a service on an authenticated client. Choose HTTP for host and path matching, HTTPS passthrough to keep website keys at the origin, or shared TCP to balance connections without interpreting them. The examples below reuse **TCP 6000**. Try one listener type at a time.

## Serve a website by hostname

Start with the native v0.2.0 [gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrps.toml) and [client](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrpc.toml) on one machine. Keep the loopback addresses, the shared global token and `client_id = "studio"`. Use OpenSSL and Python 3 for a disposable origin.

```sh
# Use a new private directory containing both sample files.
umask 077
set -C
openssl rand -base64 32 > connection.key
mkdir public
printf 'site OK\n' > public/index.html
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

Leave the HTTP server running. Open another terminal in the same directory and edit both files.

```toml
# rfrps.toml — append this rule. Keep port 6000 in auth.allow_ports.
[[routes]]
type = "http"
port = 6000
host = "app.example.test"
client = "studio"
service = "web"
```

```toml
# rfrpc.toml — replace the original TCP service. Keep client_id = "studio".
[[services]]
name = "web"
type = "http"
port = 6000
target = "http://127.0.0.1:8080"
```

`client` matches an instance using the global credential. With a named account, replace `client = "studio"` with `user = "office"` for the authenticated account on the gateway, and configure matching credentials on the client. Grant that account port 6000. Never put both selectors on one destination.

```sh
rfrps verify -c rfrps.toml
rfrpc verify -c rfrpc.toml
# Gateway terminal
rfrps -c rfrps.toml
# Client terminal
rfrpc -c rfrpc.toml
```

Once registered, use another terminal to send a request without editing DNS.

```sh
curl --noproxy '*' -fsS --resolve app.example.test:6000:127.0.0.1 http://app.example.test:6000/
rfrps proxies --domain app.example.test -j
```

Expect `site OK` and a mapping for `app.example.test`. An ordinary request to the IP alone has a different Host header and returns 404. The visitor sees HTTP and the origin receives HTTP. The tunnel between rfrps and rfrpc still defaults to TLS 1.3.

### Add a host or path

Append a second `[[routes]]` table to the gateway using the same type, port and destination with `host = "api.example.test"`. No second service is needed. For a path rule, keep the first hostname and set `path = "/api"` in the second route. Point that rule at another registered service if it has a different backend. The longest matching path segment wins. `/api` matches `/api/orders` and excludes `/apix`. The origin receives the original path.

Apply changes to an existing listener as the gateway OS user.

```sh
rfrps verify -c rfrps.toml
rfrps reload rt --dry-run -j
# Replace PREVIEW_ID with data.previewId after reviewing the changes.
rfrps reload rt --if-preview PREVIEW_ID
```

Repeat the curl check with the new hostname or path. An exact host takes precedence over a wildcard such as `*.example.test`, which covers one label. An unavailable destination does not fall back to the shorter route. Restart the gateway when opening or removing listeners, switching protocol or moving TLS termination.

For the `/api` path test, create a real file in the sample site. Run this from the same working directory. Expect `api OK`. This checks path preservation. To distinguish destinations, make the second service return different content.

```sh
mkdir -p public/api
printf 'api OK\n' > public/api/index.html
curl --noproxy '*' -fsS --resolve app.example.test:6000:127.0.0.1 http://app.example.test:6000/api/
```

## Choose where HTTPS terminates

Stop the HTTP example before switching. Keep only one route on port 6000 for this exercise. For gateway termination, place the site's certificate and private key next to the gateway file and use this rule.

```toml
# rfrps.toml — replace the HTTP route. Use a matching PEM chain and key.
[[routes]]
type = "https"
port = 6000
host = "app.example.test"
client = "studio"
service = "web"
cert_file = "site.crt"
key_file = "site.key"
```

On the client change the existing service to `type = "https"` and retain the `http://` target. Verify and restart both programs. With your private CA in `site-ca.pem`, run `curl --noproxy '*' --cacert site-ca.pem --resolve app.example.test:6000:127.0.0.1 https://app.example.test:6000/`. Expect the same content with a verified visitor certificate.

| Where the visitor's TLS ends | Gateway HTTPS route | Client HTTPS service |
|---|---|---|
| Gateway | Set both certificate files. Use the exact hostname and matching SNI and Host. | Use `http://127.0.0.1:8080` for this backend. |
| Origin | Remove both files. The gateway routes by SNI. | Use bare `127.0.0.1:8443` for a real TLS origin that serves the website certificate. |
| Client | Remove both files. The gateway routes by SNI. | Set `cert_file` and `key_file` in the service and keep the HTTP origin. |

Path routing on HTTPS requires gateway termination. All paths for that hostname must share its certificate. To open a separate encrypted connection after termination, choose an `https://` origin with a valid hostname and, if needed, set `services.ca_file` to the origin CA. The automatic tunnel certificate cannot secure a public site.

## Balance TCP connections across two clients

Use a fresh copy of the original sample pair and a second client file in a separate private directory. Share the gateway key securely. Keep `client_id = "studio"` on the first client and set `client_id = "studio-2"` at the top of the second. Both should register the original TCP service `web` on 6000. On one machine, point the second target to `127.0.0.1:8081` and start a second HTTP server there with different content.

```toml
# rfrps.toml — replace the previous route. Do not add a host or path.
[[routes]]
type = "tcp"
port = 6000
client = "studio"
service = "web"
weight = 2
replicas = [{ client = "studio-2", service = "web", weight = 1 }]

# Optional reachability checks from each client.
[routes.health]
interval_secs = 5
timeout_ms = 3000
failures = 2
successes = 1
```

Verify the files and start the gateway and both clients. Wait for the initial checks to complete.

```sh
# Gateway
rfrps proxies -p 6000 -j
curl --noproxy '*' -fsS http://127.0.0.1:6000/
# Run on each client with its own configuration.
rfrpc st web -H -c rfrpc.toml
```

Repeat the request with new connections. Both origins should be eligible. Stop one HTTP server and wait for two consecutive failed probes. New requests should use the remaining member. A successful probe after recovery brings the member back. Established connections stay with their backend. Traffic is never replayed to another member.

| Policy | Best fit | How selection works |
|---|---|---|
| `least_conn` | Default for TCP, TLS passthrough and TCPMUX | Counts pending and active work relative to weight. |
| `round_robin` | Default for HTTP and gateway-terminated HTTPS | Smooth weighted rotation per request. |
| `ip_hash` | Source affinity | The same peer IP tends to reach the same member. NAT can concentrate traffic. |

Set `balance` inside `[[routes]]` before `[routes.health]` to override the default. A weight of 2 represents twice the relative capacity of 1. It guarantees no fixed request ratio. A route accepts up to 32 members with weights 1–1000.

TCP probes connect and close. For HTTP or gateway-terminated HTTPS add `health_path = "/ready"` before `[routes.health]` and make sure the origin returns 2xx there. The Python example needs a file named `public/ready` for this path. A registration marked `running` can still be `unhealthy`. The client `-H` query asks for the gateway's latest decision without triggering new probes. If all members are unavailable, HTTP returns 503 and TCP closes the new connection.

## Share TCP by CONNECT destination

For clients that support HTTP/1.1 CONNECT, replace the previous gateway rule and its health table with a `type = "tcpmux"` route. Keep `port = 6000`, `client = "studio"` and `service = "web"`. Add `host = "app.example.test"` and `connect_port = 80`. Use only the first client, change its service type to `"tcpmux"` and keep the bare target `127.0.0.1:8080`. Restart both peers.

```sh
curl --noproxy "" --proxy http://127.0.0.1:6000 --proxytunnel http://app.example.test/
```

The destination selects a fixed route and the first client dials its own backend. A successful request returns `site OK`. Keep the plain proxy on loopback. For public deployments use a proxy certificate and route authentication as described in the [CONNECT reference](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#shared-tcp-over-connect). See also [health checks](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#load-balancing-and-health-checks) and [online certificate rotation](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#rotate-site-certificates-online).

---

**Related guides**　[Built-in backends](https://github.com/HuChengSheng/rfrp/wiki/Backends) · [Accounts and TLS](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) · [Transports and compression](https://github.com/HuChengSheng/rfrp/wiki/Transports)
