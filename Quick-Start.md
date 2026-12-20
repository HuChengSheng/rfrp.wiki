[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Start › **Quick start** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/快速开始)

Choose the **local demo** to check both programs with no permanent changes. Choose **two hosts** to publish your own application. These are independent examples. Stop the demo before reusing its ports.

## Local demo with no public listener

1. Extract the [v0.2.0 archive](https://github.com/HuChengSheng/rfrp/releases/tag/v0.2.0) for your platform. Follow [Installation](https://github.com/HuChengSheng/rfrp/wiki/Installation) to verify its checksum. Open a terminal in the directory containing `rfrps`, `rfrpc` and `docs/`.
2. Use Python 3.9 or newer. Leave TCP ports `7443`, `6000`, `6001`, `8080` and UDP ports `6000`, `8080` free on `127.0.0.1`.
3. Run the [bundled script](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/dual/demo.py). On Windows use `py -3` in place of `python3`. For a release build from source, use `--bin-dir target/release` from the repository root.

```sh
python3 docs/examples/dual/demo.py --bin-dir .
```

Look for these lines among the status tables.

```text
TCP 6000 -> 8080: HTTP response verified
UDP 6000 -> 8080: datagram verified
Store: TCP 6001 added and removed, original mappings intact
Demo complete. Temporary credentials and mappings removed.
```

The script compares the returned bytes, then adds and removes a mapping without restarting. It uses a temporary directory, a named account (`office`) and a separate instance ID (`workstation-01`). An empty client list **after** the demo is expected. For a setup that stays running, use the [manual configuration pair](https://github.com/HuChengSheng/rfrp/wiki/Configuration).

## Two hosts with automatic setup

Install both programs on their respective hosts and put them on `PATH`. The commands below use a POSIX shell. On Windows, create a private working folder for each program and run the same executable arguments there.

| Machine | Requirement |
|---|---|
| Gateway `192.168.1.3` | Replace this example IP with a reachable one. Allow TCP 7443 from clients and TCP 6000 only from intended visitors. |
| Private host | Confirm the local app works, for example with `curl -fsS http://127.0.0.1:8080/`. |

### Start the gateway

```sh
mkdir -m 700 gateway && cd gateway
rfrps
```

On first startup in an empty directory, keep `rfrps.toml`. Send only the **Connection Key** to the client over a trusted channel. Save the **dashboard password** separately for `admin` at `http://127.0.0.1:7500/` on the gateway. A non-interactive start writes `.rfrps-bootstrap`. Secure the credentials and remove that temporary file after reading it. To skip the console, use `rfrps --no-web` on first startup.

> By default a mapping listens on all IPv4 interfaces. The Connection Key authenticates the tunnel client. Protect the application separately. To allow only port 6000, stop the gateway, replace the `allow_ports` line in `[auth]` with `allow_ports = ["6000"]`, run `rfrps verify -c rfrps.toml` and start it again.

### Connect the private host

```sh
mkdir -m 700 client && cd client
rfrpc -s 192.168.1.3 -m 6000:8080
```

Enter the key at the prompt. In `6000:8080` the left port is on the gateway and the right port is on the private host. The default gateway port is `7443`. Registration saves `rfrpc.toml`. On later starts, run `rfrpc` in the same directory. With a [named account](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS), supply `--user office` and the matching token on first use.

### Verify the result

```sh
# From an allowed visitor
curl -fsS http://192.168.1.3:6000/

# In another terminal on the gateway
rfrps status
rfrps proxies -p 6000
rfrps conn -p 6000 -j
```

The response should match the private service. A short HTTP request may finish before `conn` runs. Check [port traffic and events](https://github.com/HuChengSheng/rfrp/wiki/Operations) for completed requests. If the request fails, [check the three hops](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting). Stop foreground processes with Ctrl+C when you are done. The saved files remain available for the next start.

---

**Related guides**　[Install, upgrade and roll back](https://github.com/HuChengSheng/rfrp/wiki/Installation) · [Configure a gateway and client](https://github.com/HuChengSheng/rfrp/wiki/Configuration) · [Troubleshooting](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting)
