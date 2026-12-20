[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Forward › **SSH reverse forwarding** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/SSH反向转发)

[Start with a dedicated port](#start-with-a-dedicated-port) · [Share an HTTP listener and keep a second service private](#share-an-http-listener-and-keep-a-second-service-private) · [Check the connection and deploy on separate hosts](#check-the-connection-and-deploy-on-separate-hosts)

An OpenSSH client can publish a TCP service through a native rfrp v0.2.0 gateway. The machine providing the service needs `ssh` and a private key. A private access client still uses `rfrpc` to authenticate with the gateway.

| What you want | SSH request | Where a visitor connects |
|---|---|---|
| A dedicated port | `-R 6000:127.0.0.1:8080` | Gateway TCP 6000 |
| An HTTP site on a shared port | `-R 10080:127.0.0.1:8080` | Gateway TCP 18080 with the configured Host header |
| A service restricted to a tunnel account | `-R 10600:127.0.0.1:9000` | The access client's own loopback port 16000 |

The first example uses an actual port number. In the other two, the gateway treats `10080` and `10600` as service identifiers. It opens no listener on either number.

## Start with a dedicated port

Use a new private directory on one machine. Copy [gateway.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/ssh/gateway.toml) into it. This configuration keeps the native listener on 7443, the SSH listener on 2222 and mapped ports on loopback. The native Connection Key is separate from both SSH keys.

```sh
umask 077
set -C
openssl rand -base64 32 > connection.key
# Disposable keys for a single-host lab.
ssh-keygen -q -t ed25519 -N '' -f gateway_ssh_key
ssh-keygen -q -t ed25519 -N '' -f studio
printf '[127.0.0.1]:2222 %s\n' "$(cat gateway_ssh_key.pub)" > known_hosts
mkdir public private
printf 'shared site\n' > public/index.html
printf 'private site\n' > private/index.html
rfrps verify -c gateway.toml
rfrps -c gateway.toml
```

In a second terminal, start the backend from the same directory. Serve only the public files.

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory public
```

In a third terminal, connect as the SSH user `studio` and leave the command running.

```sh
ssh -NT -p 2222 -i ./studio -o IdentitiesOnly=yes \
  -o UserKnownHostsFile=./known_hosts -o StrictHostKeyChecking=yes \
  -o ExitOnForwardFailure=yes \
  -R 6000:127.0.0.1:8080 studio@127.0.0.1
```

Run `curl --noproxy '*' -fsS http://127.0.0.1:6000/`. You should see `shared site`. The SSH client opens the connection to its own port 8080. `ExitOnForwardFailure` detects a rejected forwarding request, but a real request is still needed to test the backend.

The sample grants `studio` ports 6000 and 6001 under `[[ssh.users]]`. These ports stay reserved even when that user is offline. They are independent of the native `auth.allow_ports` policy. Replace 6000 in the SSH request with 0 to let the gateway select an available port from that user's list. Read the assigned port from OpenSSH's output.

## Share an HTTP listener and keep a second service private

Stop the SSH client and gateway with Ctrl+C. Keep the port 8080 backend, keys and `known_hosts`. Copy [routes.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/ssh/routes.toml) and [access.toml](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/ssh/access.toml) into the directory. Use the new gateway file **in place of** `gateway.toml`.

```sh
umask 077
set -C
openssl rand -base64 32 > laptop.key
rfrps verify -c routes.toml
rfrpc verify -c access.toml
rfrps -c routes.toml
```

Run the private backend in another terminal.

```sh
python3 -m http.server 9000 --bind 127.0.0.1 --directory private
```

The SSH session now supplies two named services. `[ssh.users.services]` assigns numbers to them. The HTTP route selects `site` on provider `ssh:studio`. The private rule allows only account `laptop` to request `private`.

```sh
ssh -NT -p 2222 -i ./studio -o IdentitiesOnly=yes \
  -o UserKnownHostsFile=./known_hosts -o StrictHostKeyChecking=yes \
  -o ExitOnForwardFailure=yes \
  -R 10080:127.0.0.1:8080 -R 10600:127.0.0.1:9000 studio@127.0.0.1
```

Start `rfrpc -c access.toml` in a separate terminal. After it connects, try both requests.

```sh
# Public HTTP route, restricted to gateway loopback in this lab.
curl --noproxy '*' -fsS -H 'Host: site.example.test' http://127.0.0.1:18080/
# Local PTCP listener on the authorized laptop.
curl --noproxy '*' -fsS http://127.0.0.1:16000/
```

The first returns `shared site`, the second `private site`. The private service has no public application port. Keep application authentication enabled because other local processes can also connect to the access listener.

The same gateway file also defines HTTPS passthrough on 18443 for SNI `secure.example.test` and HTTP CONNECT on 18081 for destination `shell.example.test:22`. Add `-R 10443:127.0.0.1:8443` or `-R 10022:127.0.0.1:22` only if you intend to publish those services. The HTTPS backend must present the certificate.

## Check the connection and deploy on separate hosts

```sh
ssh-keygen -lf gateway_ssh_key.pub
rfrps ssh
rfrps ts -T ssh
rfrps proxy -u studio
rfrps ev -T ssh
rfrpc info -c access.toml
```

- Compare the host key fingerprints. Generate private keys on their owners. Give the gateway only `studio.pub`, and give the SSH client the verified gateway public key. Share `laptop.key` only between the gateway and laptop.
- Set `ssh.listen` to a reachable gateway interface. Update the SSH destination and `known_hosts` entry together. Remote access clients also need a reachable native `listen` address and a matching `server` in `access.toml`. Publishing application ports beyond loopback requires a separate decision about `proxy_bind`, the SSH user's `bind` and firewall rules.
- Native SSH accepts public keys and reverse TCP forwarding. Shell commands, SFTP, password login and local forwarding are disabled. Omit `[ssh]` to disable this entry point. Restart the gateway after changing SSH configuration or key files.
- For an SSH provider, PTCP `path = "auto"` selects relay immediately and reports `ssh_relay_only`. Explicit `relay` works. The client rejects `direct` because standard OpenSSH cannot negotiate the native direct path. TLS 1.3 from the access client and SSH from the provider both terminate at the gateway. Use application-level encryption if the gateway must not see the payload.

See the [native SSH settings](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#ssh-settings) and [private TCP options](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/configuration.md#optional-direct-private-tcp). The [frp compatibility mode](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/frp.md) uses different SSH syntax.

---

**Related guides**　[Private services and virtual networks](https://github.com/HuChengSheng/rfrp/wiki/Private-Access) · [Accounts and TLS](https://github.com/HuChengSheng/rfrp/wiki/Accounts-and-TLS) · [Deployment security checklist](https://github.com/HuChengSheng/rfrp/wiki/Security)
