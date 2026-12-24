[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Configure › **Accounts and TLS** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/认证与授权)

Native mode enables **TLS 1.3 with automatic certificates** by default—most setups only need `[auth]` tokens with no manual certificate management.

## 1. Named tunnel accounts (recommended for multiple clients)

Give each account its own key. Here `enabled = false` in `[auth]` disables global login while `allow_ports` still limits the ports available to all accounts. Removing `token_file` alone is insufficient. The generated configuration uses `token`, and other configurations may use `token_env` or `token_command`. Replace the existing `[auth]` table.

```toml
# rfrps.toml
[auth]
enabled = false
allow_ports = ["6000-6999"]

[auth.users.office]
token_file = "office.token"
allow_ports = ["6000-6099"]

[auth.users.home]
token_file = "home.token"
allow_ports = []                # Private-service access only, no public ports
```

Run once in the gateway configuration directory. Securely copy only the matching key to each client’s configuration directory. Custom keys require at least 16 characters and at most 512 bytes. Avoid digits alone, repeated patterns, leading or trailing whitespace and control characters.

```sh
umask 077
openssl rand -base64 32 > office.token
openssl rand -base64 32 > home.token
```

Select the account with `auth.name`. The `client_id` does not select credentials. Omitting `name` attempts global login, which this gateway rejects.

```toml
# office client's rfrpc.toml
[auth]
name = "office"
method = "token"
token_file = "office.token"
```

After editing, disabling or rotating an account, preview and apply the update. Replace `PREVIEW_ID` with the ID from the preview.

```sh
rfrps reload users --dry-run -j
rfrps reload users --if-preview PREVIEW_ID
```

## 2. Custom gateway TLS certificate

To pin your own gateway certificate or CA, add `[tls]` on both ends (see [Your own gateway certificate](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#your-own-gateway-certificate)):

```toml
# rfrps.toml
[tls]
mode = "file"
cert_file = "gateway.crt"
key_file = "gateway.key"

```

```toml
# rfrpc.toml (set top-level server_name = "gateway.example.net" if dialing by IP)
[tls]
mode = "file"
ca_file = "issuer.pem"          # Or use_system_ca = true for public CAs
```

## 3. Mutual TLS (mTLS) & OIDC

- **Mixed Token + mTLS accounts**: Issue client certificates via `rfrps id init`, `rfrpc id req`, and `rfrps id issue --user`—see [`docs/examples/accounts/`](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/docs/examples/accounts) and [Mixed token and mTLS](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#mixed-token-and-mtls-example).
- **Standalone device `[[grants]]`**: See [`docs/examples/mtls/`](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/docs/examples/mtls) and [Device grants](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#device-grants).
- **Enterprise OIDC**: Verify signed HTTPS JWT `sub` claims—see [`docs/examples/oidc/`](https://github.com/HuChengSheng/rfrp/tree/v0.3.1/docs/examples/oidc) and [Native OIDC](https://github.com/HuChengSheng/rfrp/blob/main/docs/configuration.md#native-oidc-and-credential-helpers).
