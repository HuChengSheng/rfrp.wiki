[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **Transports and compression** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/传输与压缩)

[Start with one working mapping](#start-with-one-working-mapping) · [Share a TCP tunnel](#share-a-tcp-tunnel) · [Put a front end before the gateway](#put-a-front-end-before-the-gateway) · [Switch to QUIC](#switch-to-quic) · [Configure DNS and an outbound proxy](#configure-dns-and-an-outbound-proxy) · [Set compression per client or service](#set-compression-per-client-or-service)

The application protocol and the tunnel transport are independent. An HTTP website or UDP service can use a TCP tunnel. A TCP service can travel over QUIC. In native v0.2.0, changing the service type never turns off tunnel TLS.

## Start with one working mapping

Follow the [loopback example](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#run-the-sample-pair) with the [gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrps.toml), [client](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrpc.toml) and an HTTP app on 8080. Confirm TCP 6000 works first. Try one change at a time. Keep `listen`, `server`, credentials and application mappings unless a step says otherwise. Edit or replace the existing `[transport]` table. Declaring it twice is an error.

| Network between client and gateway | Choose | Gateway tunnel port |
|---|---|---|
| Ordinary TCP connectivity | `tcp`, the default | TCP 7443 |
| An HTTP front end routes by path and passes upgrades | `websocket` | TCP 7443 |
| Direct TLS or a layer 4 load balancer passing TLS through | `wss` | TCP 7443 |
| UDP is permitted and no outbound proxy is required | `quic` | UDP 7443 |

Control and work connections default to TLS 1.3. Token authentication uses automatic in-memory gateway certificates unless you configure your own. Connections never downgrade on handshake failure. To explicitly send plaintext, both sides need plain TCP and the separate [SCRAM configuration](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#plaintext-scram). Keep that option on independently protected networks.

## Share a TCP tunnel

For many short connections, try multiplexing on the **client only**. The default TLS gateway already accepts it.

```toml
# rfrpc.toml — replace the sample [transport] table.
[transport]
protocol = "tcp"
multiplex = true
pool_count = 0
```

```sh
# Verify the changed files before restarting the affected processes.
rfrps verify -c rfrps.toml
rfrpc verify -c rfrpc.toml

# After registration, inspect the live transport and test the application.
rfrps ts
rfrpc info -j
curl --noproxy '*' -fsS http://127.0.0.1:6000/
```

Expect TLS and MUX to be enabled in `rfrps ts`. In client JSON look for `multiplexed`. New requests share a tunnel with separate flow control. A broken tunnel closes all its streams. The client reconnects, but applications must reestablish lost connections. The default TCP client uses separate work connections. Restore that behavior by setting `multiplex = false` on the client. A gateway set to `false` rejects a request for multiplexing.

`pool_count` controls idle work connections, or idle streams with multiplexing. It accepts 0–16. The lower of the gateway cap and client request applies. The gateway defaults to 4. A client defaults to 1 without multiplexing and 0 with it. The sample explicitly sets 1. Remove that override or set 0 to open work on demand. OIDC and QUIC require multiplexing. TCPMUX service routing is independent of this switch.

## Put a front end before the gateway

For WSS replace `[transport]` on **both peers** with the following and restart them. The gateway must receive the original TLS handshake. WSS establishes TLS first, then uses HTTP/1.1 Upgrade. Set the client's top-level `server_name` to the certificate name if the dial address differs and you use a configured certificate.

```toml
# Both peers. Preserve TLS through the front end.
[transport]
protocol = "wss"
websocket_path = "/edge/tunnel"
multiplex = true
```

For an HTTP reverse proxy routing by path, change the protocol on both peers to `"websocket"`. Forward the same path and the `Upgrade` and `Connection` headers. The opening HTTP host and path are visible. TLS 1.3 runs inside the WebSocket before tunnel authentication. Keep secrets out of the path. A wrong path or a proxy stripping Upgrade prevents registration. The default path is `/rfrp`.

## Switch to QUIC

Allow inbound UDP 7443 on the gateway. With Docker publish `7443:7443/udp`. Keep the existing TCP 6000 application port. Replace the transport table on both peers and restart them.

```toml
# Both peers. The control listener now uses UDP.
[transport]
protocol = "quic"
```

Use `rfrps ts -T quic -j` and `rfrpc info -j` to inspect the tunnel, then repeat the HTTP request. To roll back, reopen TCP 7443, restore `protocol = "tcp"` on both sides and restart. There is no automatic fallback to TCP.

For public UDP services, eligible packets up to 1,200 bytes that fit the path may use QUIC DATAGRAM. Larger packets and packets of at least 1 KiB with compression enabled use reliable streams. Private UDP uses streams. The `quic_datagrams` counters describe local send, receive and drop decisions. They cannot measure loss on the network.

## Configure DNS and an outbound proxy

Return to TCP for these examples. For a remote deployment, first set the client’s top-level `server` to a reachable gateway host and port. A proxy connecting to `127.0.0.1` will reach its own loopback. Put these optional fields inside the existing client `[transport]` table, before any child table.

```toml
# Client only. Replace the example addresses with your own.
dns_server = "192.168.1.1"
dial_timeout_ms = 10000
# source_ip = "192.168.1.20"
```

The client resolves the gateway when connecting directly, or the first proxy when using a chain. Subsequent hops resolve the next destination. IP literals skip DNS. A configured resolver uses port 53 by default, ignores the hosts file and never falls back to system DNS. It does not change application backend resolution. Keep Docker DNS for Compose names unless the custom resolver can resolve them.

The timeout covers the entire dial, including DNS, proxy handshakes and tunnel authentication. `source_ip` must exist on the client and also pins direct private paths.

### Choose one proxy source

**Explicit configuration.** Append this table to the client file and restart rfrpc. Use your proxy's real host and port. `ca_file` is a trust bundle for the HTTPS proxy, independent of the gateway certificate.

```toml
# rfrpc.toml — append after the transport fields.
[transport.proxy]
type = "https"
address = "proxy.example.net:8443"
# For an authenticated proxy, set both fields below.
# user = "office"
# password_file = "proxy.pass"
# ca_file = "proxy-ca.pem"
```

For multiple hops replace the table with one `[[transport.proxy]]` table per hop, in order, up to four. HTTP CONNECT, HTTPS CONNECT and SOCKS5 are supported. Proxy authentication happens before gateway TLS. Use HTTPS or an independently protected connection for proxy credentials. A plain proxy hop can expose passwords.

**Environment.** Remove explicit proxy tables, put `proxy_from_env = true` inside `[transport]`, then start the client in the intended environment.

```sh
# Set these in the same environment that starts rfrpc.
export HTTPS_PROXY=https://proxy.example.net:8443
export NO_PROXY=localhost,127.0.0.1,.internal.example
rfrpc verify -c rfrpc.toml
rfrpc -c rfrpc.toml
```

- Explicit tables override all environment variables, including `NO_PROXY`. Environment proxy use is off by default.
- TLS TCP, WSS and QUIC consult `HTTPS_PROXY`, `HTTP_PROXY`, then `ALL_PROXY`. WebSocket and plaintext TCP check `HTTP_PROXY` first. Lowercase spellings take precedence.
- `NO_PROXY` matches the configured gateway host and optional port. CIDR matches literal IPs only. Exclusions cause no DNS query. QUIC rejects a selected proxy. A rejected or unreachable proxy never triggers a direct retry.
- Check `proxy_source`, `proxy_hops`, `custom_dns` and `last_failure` in `rfrpc info -j`. If a proxy is selected, use relay for private services. Restart after changing the proxy, its credentials, DNS or environment.

## Set compression per client or service

Only rfrpc chooses the policy. Omitting the transport setting means `auto`. A service inherits the client default unless explicitly overridden. Try this replacement on the original sample with a TCP gateway.

```toml
# rfrpc.toml — keep the top-level connection settings and [auth].
# Replace the transport and service blocks, leaving any [log] table intact.
[transport]
protocol = "tcp"
compression = "off"

[[services]]
name = "web"
port = 6000
target = "127.0.0.1:8080"
# Only this mapping uses adaptive compression.
compression = "auto"
```

| Mode | Behavior |
|---|---|
| `auto` | Try Zstandard and reduce attempts when compression is ineffective, separately in each direction. |
| `on` | Try every eligible block when the compressor is available. Keep the same savings threshold. |
| `off` | Skip compression. Useful for encrypted or precompressed data and services mixing secrets with untrusted input. |

Only application blocks of at least 1 KiB qualify. The sender keeps a compressed block when it saves at least 10%. Control messages stay uncompressed. After two misses, `auto` skips two eligible blocks. Further misses extend the skip to four, then eight. Success resets it. A twofold size change can trigger an early attempt.

For an online compression-only change, enable `local_reload = true` and `dynamic_services = true` **before starting the client**. Keep the current transport, edit only the compression fields and review the update.

```sh
# Client
rfrpc reload -c rfrpc.toml --dry-run -j
# Substitute preview_id from the response.
rfrpc reload -c rfrpc.toml --if-preview PREVIEW_ID
# Gateway
rfrps client --comp
rfrps conn --comp
```

The first gateway command shows configured policies. The second shows active flows only. Existing connections and UDP associations keep their original policy. For private relays each client sets its gateway link independently. Direct PTCP uses the access client's choice in both directions. See the [transport reference](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#transport).

---

**Related guides**　[TCP and UDP mappings](https://github.com/HuChengSheng/rfrp/wiki/Services) · [Private services and virtual networks](https://github.com/HuChengSheng/rfrp/wiki/Private-Access) · [Troubleshooting](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting)
