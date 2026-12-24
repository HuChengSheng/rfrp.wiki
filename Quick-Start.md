[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Start › **Quick start** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/快速开始)

[Install the v0.3.1 binaries](https://github.com/HuChengSheng/rfrp/wiki/Installation) first—two commands set up an encrypted TLS 1.3 tunnel and save your configuration automatically.

## Option 1: Two machines in 30 seconds (most common)

Suppose your public server is `203.0.113.10` (with TCP `7443` open for the tunnel and `6000` for your service) and your private app runs on `127.0.0.1:8080`:

### 1. Start the gateway on your public server

```sh
mkdir -m 700 gateway && cd gateway || exit 1
rfrps
```

On first run, `rfrps` writes `rfrps.toml` and prints two credentials:
- **Connection Key**: Share this securely with your private client.
- **Dashboard password**: Sign in as `admin` at `http://127.0.0.1:7500/` on the gateway (in non-interactive runs, read both credentials from `.rfrps-bootstrap` and delete that temporary file).

### 2. Start the client on your private machine

Replace `203.0.113.10` with your server address and paste the **Connection Key** when prompted:

```sh
mkdir -m 700 client && cd client || exit 1
rfrpc -s 203.0.113.10 -m 6000:8080
```

- `6000:8080` maps gateway port `6000` to local port `8080` (use `-m 0:8080` for an auto-assigned port and run `rfrpc st` in a second terminal in the client directory).
- Once registered, `rfrpc` saves `rfrpc.toml` so future runs in that folder only need `rfrpc`.

### 3. Verify

```sh
# Reach the forwarded service
curl -fsS http://203.0.113.10:6000/

# Inspect status and mappings on the gateway
rfrps status
rfrps proxies -p 6000
```

> Mappings bind to all IPv4 interfaces by default. Set `allow_ports = ["6000"]` under `[auth]` to limit which ports can be registered. Protect access to the application separately with authentication or firewall rules.

---

## Option 2: Automated single-machine demo (loopback only)

To test TCP forwarding, UDP echo, and live Store updates on `127.0.0.1` with Python 3.9+ (release archives omit `docs/`, so fetch the matching examples tree into the folder holding `rfrps` and `rfrpc`):

```sh
git clone --depth 1 --branch v0.3.1 https://github.com/HuChengSheng/rfrp.git rfrp-examples
python3 rfrp-examples/docs/examples/dual/demo.py --bin-dir .
```

For a source build, run `python3 docs/examples/dual/demo.py --bin-dir target/release` from the repository root. On Windows replace `python3` with `py -3`. Look for `Demo complete`.

---

**Next**: [Configure a gateway and client](https://github.com/HuChengSheng/rfrp/wiki/Configuration) · [Docker and Compose](https://github.com/HuChengSheng/rfrp/wiki/Docker) · [Troubleshooting](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting)
