[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Integrate › **Run with frp** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/frp兼容模式)

[Choose which endpoint to replace](#choose-which-endpoint-to-replace) · [Try it on one machine](#try-it-on-one-machine) · [Using existing files](#using-existing-files) · [Find an upstream example](#find-an-upstream-example)

This guide pairs **rfrp v0.2.0** with **official frp v0.72.0**. Pass `--mode frp` to the Rust processes and use frp configuration files. Match authentication, transport and ports on both ends. The default frp control port is 7000. Native mode uses port 7443 and its own Connection Keys, automatic certificates and `[[services]]`.

Before switching, check your proxies, authentication, plugins and platforms in the [compatibility matrix](https://github.com/HuChengSheng/rfrp/wiki/Compatibility-Matrix). With two rfrp endpoints and no frp configuration to retain, start in [native mode](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start).

## Choose which endpoint to replace

| Deployment | Gateway | Client |
|---|---|---|
| Replace the client | `frps -c frps.toml` | `rfrpc --mode frp -c frpc.toml` |
| Replace the gateway | `rfrps --mode frp -c frps.toml` | `frpc -c frpc.toml` |
| Replace both and keep the frp configuration | `rfrps --mode frp -c frps.toml` | `rfrpc --mode frp -c frpc.toml` |

## Try it on one machine

Use OpenSSL and a local HTTP service on port 8080. The sample binds both the control port and the mapped port to loopback. For separate hosts, change the listening addresses on the gateway and the server address on the client. Use a certificate for the gateway name and restrict access to the intended sources.

Copy [frps.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/frp/frps.toml) and [frpc.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/frp/frpc.toml) into a new private directory. Run the remaining commands from there. If port 8080 is free, you can start this test backend in a separate terminal. Only the `public` subdirectory is served.

```sh
mkdir public
printf 'Hello through frp\n' > public/index.html
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

Generate a test secret and a short-lived certificate in a POSIX shell. Keep existing deployments’ credentials intact.

```sh
umask 077
set -C  # Do not overwrite an existing token.
openssl rand -hex 32 > frp.token
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 7 \
  -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost" \
  -addext "basicConstraints=CA:FALSE" -keyout gateway.key -out gateway.crt
```

### Gateway file frps.toml

```toml
bindAddr = "127.0.0.1"
bindPort = 7000
proxyBindAddr = "127.0.0.1"
allowPorts = [{ single = 6000 }]
auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "frp.token"
transport.tls.force = true
transport.tls.certFile = "gateway.crt"
transport.tls.keyFile = "gateway.key"
```

### Client file frpc.toml

```toml
serverAddr = "127.0.0.1"
serverPort = 7000
auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "frp.token"
transport.tls.enable = true
transport.tls.trustedCaFile = "gateway.crt"
transport.tls.serverName = "localhost"
transport.wireProtocol = "v2"

[[proxies]]
name = "web"
type = "tcp"
localIP = "127.0.0.1"
localPort = 8080
remotePort = 6000
```

Start both processes from the same directory for this test. On separate hosts, give the client only its configuration, the token and the trusted CA or certificate. Keep the private key on the gateway. The example uses wire v2. For an endpoint that only supports v1, set `transport.wireProtocol` to `"v1"`.

Validate the configuration for each Rust endpoint you plan to run. Pick one row from the table above and start the gateway before the client.

```sh
rfrps --mode frp verify -c frps.toml
rfrpc --mode frp verify -c frpc.toml
```

The response should come from the application on port 8080.

```sh
curl -fsS http://127.0.0.1:6000/
```

The sample backend returns `Hello through frp`. On rfrpc v0.2.0 with local status enabled, the following two forms query the same mapping. When testing the other replacement direction, run `rfrps proxy 6000` on the Rust gateway.

```sh
rfrpc --mode frp -c frpc.toml st -n web -j
rfrpc status --name web --config=frpc.toml --mode=frp -j
```

When troubleshooting XTCP, `rfrpc -c frpc.toml nathole -l 127.0.0.1:0 discover --help` shows the discovery options offline. For a live probe, use your own STUN endpoints and a local address that can reach them. With the `nathole` command, `-l` selects the probe socket.

## Using existing files

- Raw frp files can use TOML, YAML, JSON or legacy INI. See `rfrpc help migrate` and `rfrps help migrate` for INI conversion options. Back up the original files in a separate directory.
- To pin the compatibility target, save the following wrapper as `launch.toml` and use `rfrpc -c launch.toml`. For the gateway, change `config_file` to `frps.toml` and use `rfrps -c launch.toml`. Check all relative paths against the working directory of the process.
- Keep token or OIDC authentication in frp mode. Use separate credentials for web management. Setting `transport.tls.force` requires TLS on the gateway. The client still needs to verify the trust root and server name.
- **OIDC token endpoint.** rfrpc v0.2.0 rejects `auth.oidc.insecureSkipVerify = true`. Remove that setting, use an HTTPS URL for `auth.oidc.tokenEndpointURL` and set `auth.oidc.trustedCaFile` to your identity provider's PEM CA bundle if it uses a private CA. The gateway certificate has a separate trust setting under `transport.tls`. Check the result with `rfrpc --mode frp verify -c frpc.toml`.
- Test a real request and inspect `rfrps proxies`, `rfrps conn` or your existing frp management interface. To roll back, stop the replacement endpoint, confirm its ports are free and restart the original program with its original files.
- If your deployment uses `tokenSource.type = "exec"`, add `--allow-unsafe=TokenSourceExec` to the Rust process that runs the helper, including during verification. Offline verification checks the configuration without running the helper. If the client is still waiting for a startup token, Ctrl+C or SIGTERM cancels the command.

```toml
# The wrapper schema and the upstream compatibility target have separate versions.
schema_version = 1
mode = "frp"

[compat]
target = "0.72.0"
config_file = "frpc.toml"
```

### Dynamic mappings in frp mode

Set `store.path = "frpc.store"` at the top of `frpc.toml` to load the frp Store file. Paths are relative to `frpc.toml`. At startup `rfrpc --mode frp` checks the destination and warns if writes are restricted. Existing readable mappings still load. Use a [writable directory mount](https://github.com/HuChengSheng/rfrp/wiki/Docker). Native `store_file` uses a separate format. Use a different file for each mode.

To read or update Store entries through the frp management API, enable the client HTTP listener separately. Put these fields before the first `[[proxies]]`, set a unique password and restart the client. `store.path` alone does not start a management API.

```toml
webServer.addr = "127.0.0.1"
webServer.port = 7400
webServer.user = "operator"
webServer.password = "REPLACE_WITH_A_UNIQUE_PASSWORD"
```

## Find an upstream example

| Task | frp reference |
|---|---|
| Forward UDP, HTTP or HTTPS | [UDP example](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#forward-dns-query-requests) · [HTTP example](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#accessing-internal-web-services-with-custom-domains-in-lan) · [HTTPS](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#enable-https-for-a-local-https-service) |
| Use private services and visitors | [STCP](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#expose-your-service-privately) · [XTCP](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#p2p-mode) |
| Configure authentication and transport | [Token and OIDC](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#authenticating-the-client) · [TLS](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#tls) · [QUIC](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#support-quic-protocol) |
| Manage backends | [Load balancing](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#load-balancing) · [Health checks](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#service-health-check) · [Client plugins](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/upstream/frp-v0.72.0.md#client-plugins) |

The bundled reference describes upstream frp. rfrp has its own dashboard and diagnostics and omits Go runtime emulation. Check the plugins, platform and version your deployment needs.

---

**Related guides**　[frp compatibility matrix](https://github.com/HuChengSheng/rfrp/wiki/Compatibility-Matrix) · [Troubleshooting](https://github.com/HuChengSheng/rfrp/wiki/Troubleshooting) · [Quick start](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start)
