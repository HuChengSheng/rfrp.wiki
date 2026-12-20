[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Start › **Examples by use case** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/示例索引)

Extract the [v0.2.0 archive](https://github.com/HuChengSheng/rfrp/releases/tag/v0.2.0) and open [`docs/examples/`](https://github.com/HuChengSheng/rfrp/tree/v0.2.0/docs/examples). The file links below point to the same tag. Choose **Raw** on GitHub to save the file itself. Run one set at a time because the examples reuse ports.

## Choose a file set

| Goal | Files | Instructions |
|---|---|---|
| Check TCP, UDP and Store | [Demo script](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/dual/demo.py) · [Gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/dual/gateway.toml) · [Client](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/dual/client.toml) | [Local demo](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start) · [Change a mapping](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes) |
| One TCP mapping | [rfrps.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrps.toml) · [rfrpc.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrpc.toml) | [Create a key and test HTTP](https://github.com/HuChengSheng/rfrp/wiki/Configuration) |
| Share an HTTP port by hostname | [Gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/split/gateway.toml) · [Client](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/split/client.toml) · [Route](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/split/rules/http.toml) · [Service](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/split/rules/site.toml) | [Includes and environment variables](https://github.com/HuChengSheng/rfrp/wiki/Configuration) |
| Token and mTLS on one listener | [Gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/accounts/rfrps.toml) · [Office](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/accounts/office.toml) · [Home](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/accounts/home.toml) | [Mixed authentication](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) |
| Certificate-based device grants | [Gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/mtls/rfrps.toml) · [Client](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/mtls/rfrpc.toml) | [Issue certificates](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) |
| OIDC with your identity provider | [Gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/oidc/rfrps.toml) · [Client](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/oidc/rfrpc.toml) | [Issuer, audience and token source](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) |
| Private TCP and UDP | [Gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/private/gateway.toml) · [Provider](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/private/provider.toml) · [Access](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/private/access.toml) | [No public service port](https://github.com/HuChengSheng/rfrp/wiki/Private-Access) |
| Virtual network | [Gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/vnet/gateway.toml) · [Provider](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/vnet/provider.toml) · [Access](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/vnet/access.toml) | [TUN requirements](https://github.com/HuChengSheng/rfrp/wiki/Private-Access) |
| SSH reverse forwarding | [Gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/ssh/gateway.toml) · [Routes](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/ssh/routes.toml) · [Access](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/ssh/access.toml) | [OpenSSH and public keys](https://github.com/HuChengSheng/rfrp/wiki/SSH) |
| Docker Compose | [One host](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/docker/compose.yaml) · [Gateway](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/docker/compose.gateway.yaml) · [Client](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/docker/compose.client.yaml) | [Images and volumes](https://github.com/HuChengSheng/rfrp/wiki/Docker) |
| Replace one frp endpoint | [frps.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/frp/frps.toml) · [frpc.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/frp/frpc.toml) | [frp v0.72.0 and TLS](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility) |
| Embed the client or gateway in Rust | [Client](https://github.com/HuChengSheng/rfrp/tree/v0.2.0/sdk/rust/client/examples) · [Server](https://github.com/HuChengSheng/rfrp/tree/v0.2.0/sdk/rust/server/examples) | [Run the v0.2.0 SDK examples](https://github.com/HuChengSheng/rfrp/wiki/Rust-SDK) |
| Linux service | [systemd template](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrp@.service) | [Installation](https://github.com/HuChengSheng/rfrp/wiki/Installation) |

## Keep the right files together

1. **Preserve directories.** Keep `rules/` under `split/`, both TOML files next to the single-host Compose file, and both demo configurations next to the script.
2. **Prepare credentials.** Outside the automatic demo, follow the linked recipe for keys, certificates or an identity provider. Private keys belong on the machine that uses them.
3. **Verify files and test a request.** Run `verify -c` on the root files from the service environment. Confirm the ports are available, the backend is reachable and the application returns the expected result.
4. **Keep persistent state.** Preserve the configuration directory across container recreation. When using `store_file`, keep the Store too. Check for conflicts with static mappings under [Live changes](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes).

---

**Related guides**　[Configure a gateway and client](https://github.com/HuChengSheng/rfrp/wiki/Configuration) · [TCP and UDP mappings](https://github.com/HuChengSheng/rfrp/wiki/Services) · [Run with frp](https://github.com/HuChengSheng/rfrp/wiki/frp-Compatibility)
