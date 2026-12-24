[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Operate › **CLI, dashboard and monitoring** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/运行与监控)

## 1. Everyday CLI inspection

Run as the same OS user that started the process (add `-j` for JSON output):

```sh
# On the gateway
rfrps status              # Totals and cumulative traffic since startup (includes open streams)
rfrps clients             # Online client sessions (add --comp for compression policies)
rfrps proxies -p 6000     # Mappings on port 6000
rfrps conn -p 6000        # Active connections (use `rfrps ev` for recent registration events)
rfrps pool -w             # Work-connection pool waits and timeouts

# On the client
rfrpc st                  # Mapping status and RESET counts (add -H to query gateway route health)
rfrpc info -j             # Session phase, pool stats, and last_failure diagnostics
```

## 2. Web dashboard & read-only API

Auto-bootstrapped `rfrps` enables the dashboard automatically; for handwritten `rfrps.toml` files, add `[web]` and open `http://127.0.0.1:7500/` on the gateway:

```toml
[web]
enabled = true
listen = "127.0.0.1:7500"   # Non-loopback addresses require cert_file and key_file
user = "admin"
password = "REPLACE_WITH_UNIQUE_PASSWORD"
```

- Drill down from **Clients → Mappings → Connections**, or open **Port traffic** to inspect cumulative bytes across closed and active connections since startup.
- For a generated TOML with `web.password_hash`, run `rfrps admin reset -c rfrps.toml` in the gateway directory. Non-interactive resets write `.rfrps-admin-reset`. Collect the password securely and remove that temporary file. For `web.password`, edit the protected configuration directly. Restart `rfrps` in either case.
- Read-only JSON API: `curl -fsS -u admin http://127.0.0.1:7500/api/rfrp/v1/clients` (plus `/mappings`, `/connections`, `/events`).

**Release checks.** The version in the sidebar identifies the running gateway. Green means it matches the latest stable release in its major series, amber means an update is available and gray means the check was inconclusive. **v0.3.0 and v0.3.1** cache a successful check for six hours. Reload the page after the gateway cache expires. **The main branch after v0.3.1** checks every 15 minutes while visible and retries after 5 minutes on failure. Open the version panel and click the refresh icon next to **Latest** to check immediately. This does not install an update.

![Gateway traffic totals by port](https://raw.githubusercontent.com/wiki/HuChengSheng/rfrp/images/traffic.png)

## 3. Prometheus metrics

Expose a dedicated loopback metrics endpoint in `rfrps.toml` without enabling the dashboard:

```toml
[metrics]
enabled = true
listen = "127.0.0.1:9091"
```

Scrape `http://127.0.0.1:9091/metrics` for `rfrp_native_sessions`, `rfrp_native_mappings`, `rfrp_native_connections`, and `rfrp_native_payload_bytes_total`, and probe `/healthz` for liveness.
