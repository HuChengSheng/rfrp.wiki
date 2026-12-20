[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Configure › **Accounts and TLS** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/认证与授权)

[Choose how a client signs in](#choose-how-a-client-signs-in) · [Give one client a single port](#give-one-client-a-single-port) · [Understand the two permission checks](#understand-the-two-permission-checks) · [Choose a certificate and plan renewal](#choose-a-certificate-and-plan-renewal) · [Rotate or revoke a key](#rotate-or-revoke-a-key)

In native mode, give each person or device that needs separate permissions its own tunnel account. The gateway authenticates that account before it accepts a mapping. A dashboard login controls access to the console. It grants no tunnel access.

## Choose how a client signs in

| Situation | Start with | What to provision |
|---|---|---|
| A small deployment with no certificate infrastructure | Token and automatic TLS | A different random Connection Key for each account |
| Clients must verify a gateway DNS name | Token and file-based TLS | A gateway certificate and key, plus a trust root on each client |
| Managed devices already have certificates | Account mTLS | A trusted client CA and each device's public certificate or fingerprint |
| An identity provider issues short-lived access tokens | OIDC | An HTTPS issuer, audience, signed subject and a trusted gateway certificate |

Token, mTLS and OIDC accounts can share one TLS 1.3 listener. Choose one method per account. Independent device grants use a separate configuration model. Keep `[[grants]]` and `[auth]` in separate deployments. See [device grants](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#device-grants).

## Give one client a single port

Use rfrp v0.2.0 on both ends. This lab runs on one host with `rfrps`, `rfrpc`, OpenSSL, Python 3 and curl. Work in a new private directory. Generate the two credentials once. Serve the separate `www` directory so that the keys and configuration files stay outside the document root.

```sh
umask 077
set -C
openssl rand -base64 32 > office.key
openssl rand -base64 32 > laptop.key
mkdir www
printf 'office online\n' > www/index.html
python3 -m http.server 8080 --bind 127.0.0.1 --directory www
```

Save the gateway configuration as `rfrps.toml`.

```toml
listen = "127.0.0.1:7443"
proxy_bind = "127.0.0.1"

[auth]
# A port ceiling without a credential leaves global login disabled.
allow_ports = ["6000-6009"]

[auth.users.office]
token_file = "office.key"
allow_ports = ["6000"]

[auth.users.laptop]
token_file = "laptop.key"
allow_ports = []
```

Save the client configuration as `rfrpc.toml` in the same directory.

```toml
server = "127.0.0.1:7443"
client_id = "office-01"

[auth]
name = "office"
token_file = "office.key"

[[services]]
name = "web"
port = 6000
target = "127.0.0.1:8080"
```

Start the gateway and client in separate terminals from this directory.

```sh
# Gateway
rfrps verify -c rfrps.toml && rfrps -c rfrps.toml
```

```sh
# Client
rfrpc verify -c rfrpc.toml && rfrpc -c rfrpc.toml
```

From another terminal, check the permissions, ownership and traffic path.

```sh
rfrps usr office -j
rfrps client -u office
rfrps proxy -u office
curl --noproxy '*' -fsS http://127.0.0.1:6000/
```

Expect `office online`. The `office` account can publish only 6000. The `laptop` account can log in but has no public ports. Private service access requires an explicit rule even for an account with no public ports.

## Understand the two permission checks

The gateway intersects a named account's port list with `auth.allow_ports`. Omitting the account list inherits the gateway range. An empty list denies every public port. Omitting the **gateway** range defaults to 1024–65535. A permitted port must still be free.

An unnamed login requires a credential directly under `[auth]`. To enable it, generate a third key and set `token_file = "global.key"` in that table. Omit `auth.name` on clients using this key. Use `rfrps users --user=` to inspect global access. A named login never falls back to the global key.

Use `client_id` to distinguish running instances. Renaming it cannot change an account's permissions. Clients using the same account share its privileges. For separate hosts, set a reachable gateway `listen` address, update `server` on the client and distribute only that client's credential. Change `proxy_bind` separately if visitors also need remote access.

## Choose a certificate and plan renewal

With the token example, omit `[tls]` on both ends. The gateway creates a 90-day certificate in memory, checks it hourly and rotates it when 30 days remain. The key stays valid across rotations and restarts. The client stores no gateway certificate. The login binds its token proof to the TLS channel. Use a non-sensitive account alias because automatic TLS sends that alias during authentication.

For a known gateway identity, configure [file-based TLS](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#your-own-gateway-certificate). Set `tls.mode = "file"` on both peers, configure `tls.cert_file` and `tls.key_file` on the gateway, and select either `tls.ca_file` or `tls.use_system_ca = true` on the client. Set the top-level `server_name` when the dial address differs from the certificate name.

- **mTLS** adds client authentication. The gateway trusts the client CA through `tls.ca_file` and binds the account to either `cert_file` or `fingerprint`. The client's certificate and private key go under `[auth]`. Keep each private key with its owner. Review the [mixed-account enrollment and renewal example](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#mixed-token-and-mtls-example) before replacing a pinned leaf.
- **OIDC** requires file-based TLS and multiplexing. Match the signed `sub` in the gateway's account table. Use a JWT access token with `typ=at+jwt` or `application/at+jwt`. The gateway verifies issuer, audience, signature and time. If renewal fails, the original expiry still closes the session. There is no online revocation query. Configure gateway trust and identity provider trust independently using the [gateway template](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/oidc/rfrps.toml) and [client template](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/oidc/rfrpc.toml).

## Rotate or revoke a key

For a file-backed token, install the new value securely on the client and gateway before reloading users. The old session ends on rotation. The client reads its token file again on reconnect. For revocation, replace the contents of the account table with `enabled = false`.

```sh
rfrps verify -c rfrps.toml
rfrps reload users --dry-run -j
# Check data.changes and data.retiredSessions, then substitute data.previewId.
rfrps reload users --if-preview PREVIEW_ID
rfrps ev -u office
```

If the preview has expired, review a fresh one. Revocation affects all sessions using that account. Check [account and port rules](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#tunnel-accounts) before restoring or reusing a name.

---

**Related guides**　[Deployment security checklist](https://github.com/HuChengSheng/rfrp/wiki/Security) · [Live configuration changes](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes) · [Private services and virtual networks](https://github.com/HuChengSheng/rfrp/wiki/Private-Access)
