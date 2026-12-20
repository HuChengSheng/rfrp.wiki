[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **Private services and virtual networks** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/私有访问)

[Try a private website and UDP echo](#try-a-private-website-and-udp-echo) · [Prefer direct access for TCP](#prefer-direct-access-for-tcp) · [Pause one service](#pause-one-service) · [Connect two hosts at the IP layer](#connect-two-hosts-at-the-ip-layer)

Give a laptop access to one private application without publishing the application port on the gateway. Native v0.2.0 uses two rfrpc processes. The **provider** can reach the application. The **access client** opens a local listener for the laptop. The gateway authenticates and authorizes both.

| Choose | What the authorized peer gets | Paths |
|---|---|---|
| `ptcp` | A local TCP listener for one service | Direct QUIC or gateway relay |
| `pudp` | A local UDP listener for one service | Gateway relay only |
| `vnet` | A bidirectional IP link to one virtual peer | Direct QUIC or gateway relay |

## Try a private website and UDP echo

Start with the **complete files** in this table, in place of any public mapping example. Use a new private directory on one machine for this exercise. The files already contain matching names, so there is no need to append rules.

| Process | File | What it controls |
|---|---|---|
| Gateway | [gateway.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/private/gateway.toml) | `allow_ports = []` grants no public ports. Two `[[private_services]]` rules allow only `laptop` to visit `studio`. |
| Provider | [provider.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/private/provider.toml) | Account `studio` registers `web` and `echo`. Targets are TCP and UDP on `127.0.0.1:8080`. Omit `port` and `listen`. |
| Access client | [access.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/private/access.toml) | Account `laptop` binds TCP and UDP on `127.0.0.1:16000` under `[[access]]`. |

Generate two independent keys and verify the files. Names in `provider` and `allow` are authenticated account names. The instance labels `studio-01` and `laptop-01` grant no access.

```sh
umask 077
set -C
openssl rand -base64 32 > studio.key
openssl rand -base64 32 > laptop.key
rfrps verify -c gateway.toml
rfrpc verify -c provider.toml
rfrpc verify -c access.toml
```

Use separate terminals in the same directory. If you already run an HTTP app on 8080, skip terminal 1.

```sh
# Terminal 1. Serve only the public subdirectory.
mkdir public
printf 'private web OK\n' > public/index.html
python3 -m http.server 8080 --bind 127.0.0.1 --directory public

# Terminal 2. Start the gateway.
rfrps -c gateway.toml
# Terminal 3. Start the provider.
rfrpc -c provider.toml
# Terminal 4. Start the access client.
rfrpc -c access.toml
```

After both clients connect, run these checks. The example should return `private web OK`. A status of `listening` only confirms that the local port is open. An actual request also exercises the gateway policy and the provider's backend.

```sh
# Access client
rfrpc st -c access.toml -t ptcp
curl --noproxy '*' -fsS http://127.0.0.1:16000/
rfrpc info -c access.toml -j
# Gateway
rfrps proxies -t pudp
```

For UDP, run the first block on the provider and the second on the laptop within one minute. Expect `UDP OK`.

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
# Access terminal. Check the full datagram.
python3 - <<'PY'
import socket
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
    s.settimeout(5)
    s.connect(("127.0.0.1", 16000))
    s.send(b"hello udp")
    if s.recv(65535) != b"hello udp":
        raise SystemExit("Unexpected reply")
    print("UDP OK")
PY
```

For separate hosts, make the gateway `listen` address reachable and edit `server` on both clients. The gateway needs both keys. Give each client only its own key. Keep the access listener on loopback and authenticate the application. Other local programs can connect to the same listener. For end-to-end privacy through a relay, use application-level HTTPS or SSH. The gateway terminates the two TLS tunnels.

## Prefer direct access for TCP

The sample starts in relay mode because direct access requires authorization. For `web`, edit these **existing** files, then verify and restart the gateway and provider.

1. In `gateway.toml` uncomment `direct_ports = [7444, 7445]` at the top **before** `[auth]`. Enable `direct = true` in the `web` rule only. Allow UDP 7444 and 7445 on the gateway, preserving the numbers when publishing container ports.
2. In `provider.toml` enable `direct = true` on the `web` service. Keep the normal TLS 1.3 tunnel and avoid outbound proxies for direct paths.
3. In `access.toml` choose `path` inside the `web` access table. Omission means `"auto"`. Leave `path` off the `echo` entry.

| Access policy | When a connection starts |
|---|---|
| `auto` | Try an eligible LAN path, then a mapped path, then relay if direct setup fails. Without direct permission, go straight to relay. |
| `direct` | Try the two direct paths only. Fail when direct access is unavailable. |
| `relay` | Skip direct probes and use the gateway. |

A shared IPv4 exit or IPv6 `/64` makes LAN discovery eligible. Peers check their local networks and authenticate the QUIC connection. A successful LAN connection avoids external mapping probes. Otherwise the gateway's two UDP sockets observe the available mappings. Unstable mappings and restrictive firewalls can prevent direct connections. There is no external STUN dependency.

Make a new request and inspect `access[].routing` with `rfrpc info -c access.toml -j`. Look for `last_path` equal to `lan`, `direct`, `relay` or `refused`. An automatic fallback can suppress new probes for five seconds. The gateway counts only relayed payload bytes. Losing an established path closes the flow. A new request can select a new path.

An [OpenSSH provider](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#shared-routes-and-private-access-over-ssh) uses the gateway relay. A client using a proxy also needs relay. Keep `auto` or select `relay` for those deployments.

## Pause one service

In the gateway file, change only the `web` rule's `allow` list to `[]`. Review and apply the change as the user running the gateway.

```sh
rfrps verify -c gateway.toml
rfrps reload priv --dry-run -j
# Replace PREVIEW_ID with the reviewed data.previewId.
rfrps reload priv --if-preview PREVIEW_ID
rfrps info -j
```

Existing connections to that service close, including direct flows. The provider may remain registered and `echo` still works. Restore `allow = ["laptop"]` and use a fresh preview to allow new requests. Access listener changes are separate. Enable `local_reload` and `dynamic_services` before starting the access client and use [listener reload](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#reload-private-access-listeners) to change the local port.

## Connect two hosts at the IP layer

Use VNET only when both peers need IP connectivity. Services listening on all interfaces may become reachable through the tunnel. Apply host firewall rules. For one application keep the smaller access scope of PTCP or PUDP.

Stop the previous exercise. Use the **three VNET files** in separate working directories and preserve the account keys. Run the two clients on different hosts or in different network namespaces. Linux clients require a TUN device and network administration privileges. In Docker supply `--device /dev/net/tun --cap-add NET_ADMIN` and ensure the process has the capability. The gateway needs neither.

- [Gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/vnet/gateway.toml) grants exactly one peer per rule. Remove the rule to suspend the link.
- [Provider](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/vnet/provider.toml) uses `10.223.189.1/24` with peer `10.223.189.2`.
- [Access client](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/vnet/access.toml) uses `10.223.189.2/24` with peer `10.223.189.1`.

Replace `gateway.example.net` in both client files. Choose an unused subnet and update both addresses and peer values together. No application port, target or local bind is needed. Start the three programs on their respective hosts.

```sh
# Gateway
rfrps verify -c gateway.toml
rfrps -c gateway.toml
# Studio host
rfrpc verify -c provider.toml
rfrpc -c provider.toml
# Laptop
rfrpc verify -c access.toml
rfrpc -c access.toml
```

Check `vnet.online_peers` and `vnet.peer_errors`. If ICMP is allowed, try both directions. Otherwise connect to a service bound to the virtual address.

```sh
# Laptop
rfrpc info -c access.toml -j
ping -c 3 10.223.189.1
# Studio host
ping -c 3 10.223.189.2
# Gateway
rfrps conn -t vnet
```

Only packets between the configured addresses can cross the link. Other LAN hosts do not gain routes through it. The same direct policy applies as for PTCP. Restart clients after changing interface addresses or peers. See [VNET settings and platform limits](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#virtual-network).

---

**Related guides**　[Accounts and TLS](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) · [Transports and compression](https://github.com/HuChengSheng/rfrp/wiki/Transports) · [SSH reverse forwarding](https://github.com/HuChengSheng/rfrp/wiki/SSH)
