[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Operate › **Deployment security checklist** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/安全部署)

[Check each listener](#check-each-listener) · [Keep credentials separate](#keep-credentials-separate) · [Verify access before rollout](#verify-access-before-rollout) · [Report a problem](#report-a-problem)

Start with one question for each listener. **Which machines should be able to reach it?** Test the answer from an allowed host and from a second host you control outside that group.

## Check each listener

| Traffic | Example | What to check |
|---|---|---|
| Gateway control and tunnel | TCP 7443 | Restrict `listen` and the firewall to the clients that need it. QUIC uses UDP. |
| Application | TCP 6000 | Use `proxy_bind` to choose the interface and `auth.allow_ports` to limit which ports the client may register. Apply visitor authorization at the application or reverse proxy. |
| Browser console | TCP 7500 | Keep it on loopback. A non-loopback listener needs its own HTTPS certificate, key and login. |
| Metrics | TCP 9091 in this example | The optional Prometheus endpoint is anonymous. Restrict access to the local collector. |
| Private backend | `127.0.0.1:8080` | Keep the origin reachable by `rfrpc`. In Docker, use the intended internal service network. |

If a reverse proxy in the gateway’s network namespace is the only caller, set the **root field** `proxy_bind = "127.0.0.1"` in the gateway file and restart after verification. This applies to all mappings using that bind address. For selected peers only, see [private services](https://github.com/HuChengSheng/rfrp/wiki/Private-Access). For a Docker bridge with the reverse proxy on the host, keep the container listener on `0.0.0.0` and publish `127.0.0.1:6000:6000/tcp` on the host.

## Keep credentials separate

- Keep the tunnel encrypted. With token authentication, automatic TLS 1.3 is the default. For a fixed gateway name and your own trust roots, follow [Accounts and TLS](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS). Configure browser HTTPS separately.
- Give each independently managed client a distinct credential under `[auth.users.NAME]`. Set `auth.name` on that client. To migrate from automatic token setup to named access only, remove both `method = "token"` and the global token source from `[auth]`. Keep the global `allow_ports` and the named tables. `client_id` labels instances and grants no access.
- Use distinct secrets for the dashboard and application. Store keys and backups outside a static content directory. On Unix, prefer owner-only access and ensure the service identity can read the files. A writable directory is needed for generated files and Store updates. See [Docker mount examples](https://github.com/HuChengSheng/rfrp/wiki/Docker).
- For sensitive traffic mixed with untrusted input, disable compression for that service with `compression = "off"`. Verify the effective settings in [Transports](https://github.com/HuChengSheng/rfrp/wiki/Transports).

## Verify access before rollout

Use the [named account example](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS). Confirm the account can register its intended port, that no unexpected mappings were created, and that an allowed caller gets the expected response.

```sh
# On the gateway, as the service user
rfrps usr office -j
rfrps proxy -u office
rfrps ev -u office
```

![Example connection details with synthetic data](https://raw.githubusercontent.com/wiki/HuChengSheng/rfrp/images/connections.png)

If a token is exposed, disable or rotate the affected credential, [preview and apply the change](https://github.com/HuChengSheng/rfrp/wiki/Live-Changes), and check retired sessions and subsequent logins. Rotate a disclosed dashboard password separately. For an automatically generated `password_hash`, run `rfrps admin reset -c rfrps.toml` privately and restart the gateway.

## Report a problem

Use the [private vulnerability form](https://github.com/HuChengSheng/rfrp/security/advisories/new) for suspected security defects. Include both versions, mode, affected component, and a minimal reproduction with test data. Remove credentials, cookies, real addresses and customer data. See the [security policy](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/SECURITY.md). For ordinary usage questions, use [Issues](https://github.com/HuChengSheng/rfrp/issues).

---

**Related guides**　[Accounts and TLS](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) · [Docker and Compose](https://github.com/HuChengSheng/rfrp/wiki/Docker) · [CLI, dashboard and monitoring](https://github.com/HuChengSheng/rfrp/wiki/Operations)
