[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Start › **Install, upgrade and roll back** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/安装与升级)

[Choose the right download](#choose-the-right-download) · [Install from an archive](#install-from-an-archive) · [Linux packages](#linux-packages) · [Build from source](#build-from-source) · [Start a tunnel](#start-a-tunnel) · [Run as a Linux service](#run-as-a-linux-service) · [Backup, upgrade and rollback](#backup-upgrade-and-rollback)

## Choose the right download

Install **`rfrps` on the gateway** and **`rfrpc` on the private host**. By default, the client opens an outbound tunnel to TCP 7443 on the gateway. Visitors use the published application port.

**Native v0.1.1 and v0.2.0 cannot connect to each other.** For an existing deployment, read the upgrade and backup steps below before replacing either program.

| Host | Download |
|---|---|
| Linux, macOS, Windows, FreeBSD, OpenBSD, Android | A [v0.2.0 archive](https://github.com/HuChengSheng/rfrp/releases/tag/v0.2.0) with both binaries and examples |
| Debian 12 amd64 or Rocky Linux 9 x86_64 | One package per role, from the release or the [signed repository](https://huchengsheng.github.io/rfrp/) |
| Docker | [Compose examples](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/docker.md) using `huchengsheng/rfrps:0.2.0` and `huchengsheng/rfrpc:0.2.0` |

## Install from an archive

On Unix, check `uname -s` and `uname -m`. For `x86_64` choose `amd64`. For `aarch64` or Apple Silicon choose `arm64`. Linux archives require glibc and libgcc. A container is an alternative on musl or older Linux hosts.

| Platform | CPU suffixes |
|---|---|
| `linux` | `amd64`, `arm64`, `arm` (ARMv5TE), `arm_hf` (ARMv7), `riscv64`, `loong64`, `mips_hf`, `mipsle_hf`, `mips64`, `mips64le` |
| `windows`, `darwin`, `freebsd`, `openbsd` | `amd64`, `arm64` |
| `android` | `arm64` (Android 9+, CLI) |

### Linux and macOS

Run in a new download directory. Set `platform` for your machine. A missing or mismatched checksum stops extraction.

```sh
(
  set -eu
  platform=linux_amd64  # Examples: linux_arm64 or darwin_arm64
  base=https://github.com/HuChengSheng/rfrp/releases/download/v0.2.0
  archive="rfrp_0.2.0_${platform}.tar.gz"
  curl -fsSLO "$base/$archive"
  curl -fsSLO "$base/rfrp_sha256_checksums.txt"
  awk -v f="$archive" '$2 == f {print; n++} END {exit n != 1}' rfrp_sha256_checksums.txt > selected.sha256
  if command -v sha256sum >/dev/null; then
    sha256sum -c selected.sha256
  else
    shasum -a 256 -c selected.sha256
  fi
  tar -xzf "$archive"
)
```

Enter the extracted directory. Run `./rfrps` or `./rfrpc` there, or install the role for this machine on your PATH.

```sh
role=rfrpc  # Use rfrps on the gateway.
sudo install -m 0755 "./$role" "/usr/local/bin/$role"
"/usr/local/bin/$role" --version
```

### Windows PowerShell

Start in an empty directory. Choose `windows_arm64` on Windows on ARM.

```powershell
$ErrorActionPreference = "Stop"
$base = "https://github.com/HuChengSheng/rfrp/releases/download/v0.2.0"
$dir = "rfrp_0.2.0_windows_amd64"
Invoke-WebRequest "$base/$dir.zip" -OutFile "$dir.zip"
Invoke-WebRequest "$base/rfrp_sha256_checksums.txt" -OutFile "checksums.txt"
$sha = (Get-FileHash -Algorithm SHA256 -LiteralPath "$dir.zip").Hash.ToLowerInvariant()
if (-not ([IO.File]::ReadAllLines("$PWD/checksums.txt") -contains "$sha  $dir.zip")) {
    throw "SHA-256 mismatch"
}
Expand-Archive -LiteralPath "$dir.zip" -DestinationPath .
Set-Location -LiteralPath $dir
.\rfrpc.exe --version
.\rfrps.exe --version
```

### Verify both programs locally

The first number from `--version` should be `0.2.0`. The second, `0.72.0`, is the frp compatibility baseline. From the directory containing both binaries and `docs/`, run the [included demo](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/dual/demo.py) with Python 3.9+. Windows users can replace `python3` with `py -3`.

```sh
python3 docs/examples/dual/demo.py --bin-dir .
```

The loopback demo needs TCP 7443, 6000, 6001 and 8080, plus UDP 6000 and 8080. The Linux amd64 release check verified the HTTP response and UDP payload on 6000 and added and removed TCP 6001 without disturbing the original mappings. `Demo complete` confirms cleanup.

## Linux packages

To pin v0.2.0, choose one of the following files and check its `sha256sum` against the [release manifest](https://github.com/HuChengSheng/rfrp/releases/download/v0.2.0/rfrp_sha256_checksums.txt). For routine updates use a signed repository instead. The repository tracks the latest stable release.

| Platform | Private host | Gateway |
|---|---|---|
| Debian 12 | [rfrpc.deb](https://github.com/HuChengSheng/rfrp/releases/download/v0.2.0/rfrpc_0.2.0-1_amd64.deb) | [rfrps.deb](https://github.com/HuChengSheng/rfrp/releases/download/v0.2.0/rfrps_0.2.0-1_amd64.deb) |
| Rocky Linux 9 | [rfrpc.rpm](https://github.com/HuChengSheng/rfrp/releases/download/v0.2.0/rfrpc-0.2.0-1.el9.x86_64.rpm) | [rfrps.rpm](https://github.com/HuChengSheng/rfrp/releases/download/v0.2.0/rfrps-0.2.0-1.el9.x86_64.rpm) |

```sh
# Choose one local package. Replace rfrpc with rfrps on the gateway.
sudo apt install ./rfrpc_0.2.0-1_amd64.deb
# Or, on Rocky Linux 9:
sudo dnf install ./rfrpc-0.2.0-1.el9.x86_64.rpm
```

### Signed repositories

Install curl, GnuPG and CA certificates. Verify the full fingerprint `D6CD 8E87 06D0 6A86 A64C 725B D13C C525 645B 23AD`. Stop if it differs.

```sh
curl -fsSLo rfrp.asc https://huchengsheng.github.io/rfrp/rfrp.asc
gpg --show-keys --fingerprint rfrp.asc
```

#### Debian 12 amd64

```sh
sudo install -D -m 0644 rfrp.asc /etc/apt/keyrings/rfrp.asc
echo 'deb [arch=amd64 signed-by=/etc/apt/keyrings/rfrp.asc] https://huchengsheng.github.io/rfrp/apt bookworm main' | sudo tee /etc/apt/sources.list.d/rfrp.list
sudo apt update
sudo apt install rfrpc  # On the gateway install rfrps.
```

#### Rocky Linux 9 x86_64

```sh
sudo install -D -m 0644 rfrp.asc /etc/pki/rpm-gpg/RPM-GPG-KEY-rfrp
sudo tee /etc/yum.repos.d/rfrp.repo >/dev/null <<'EOF'
[rfrp]
name=rfrp stable
baseurl=https://huchengsheng.github.io/rfrp/rpm/el9/x86_64/
enabled=1
includepkgs=rfrpc,rfrps
gpgcheck=1
repo_gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-rfrp
EOF
sudo dnf install rfrpc  # On the gateway install rfrps.
```

Check both prompts if DNF asks about metadata and package signatures separately. Repository RPMs have an additional signature and different digests from the GitHub files. Both packages install under `/usr/bin` and can coexist. Installation creates no credentials and leaves the service stopped.

## Build from source

Use the `v0.2.0` tag and its `Cargo.lock` for the [matching examples](https://github.com/HuChengSheng/rfrp/wiki/Examples). For development builds, replace `--branch v0.2.0` with `--branch main`. Record `git rev-parse HEAD` to match the source revision on both hosts.

Install Git, Rust with Cargo (tested with 1.97.1), a C/C++ toolchain, CMake and Perl. Debian 12 packages include `build-essential cmake perl pkg-config`. A normal build uses the checked-in dashboard bundle.

```sh
git clone --branch v0.2.0 --depth 1 https://github.com/HuChengSheng/rfrp.git
cd rfrp
git rev-parse HEAD
cargo build --locked --release --bin rfrps --bin rfrpc
./target/release/rfrps --version
./target/release/rfrpc --version
```

On Linux and macOS you can run the [TCP and UDP demo](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start) from the repository root. It starts both endpoints and two local backends and verifies the returned bytes. The second command makes the current binaries available to the remaining examples in this shell.

```sh
python3 docs/examples/dual/demo.py --bin-dir target/release
export PATH="$PWD/target/release:$PATH"
```

On Windows use the `.exe` files under `target\release`. With GNU Make, `make release` builds the workspace binaries. Only after modifying the Vue console, run `make web` with Docker available, then rebuild the gateway. To export Linux binaries using Docker without a host Rust installation, run the following command from the repository root.

```sh
docker build --target binaries --output type=local,dest=./out .
./out/rfrps --version
```

Run the exported Linux programs on a matching Linux system. The [Docker deployment guide](https://github.com/HuChengSheng/rfrp/wiki/Docker) covers building and running the two images.

## Start a tunnel

Run `rfrps` in a new private directory on the gateway. Save the Connection Key separately from the dashboard password. Without a terminal, collect these from `.rfrps-bootstrap` privately and remove that temporary file. Keep `rfrps.toml`.

Before sharing the key, check `proxy_bind` and replace the `allow_ports` line in `[auth]` with `allow_ports = ["6000"]` if you need only that port. Run `rfrps verify -c rfrps.toml` and restart. Mappings bind to all IPv4 interfaces by default. Restrict external access and enable authentication on the application.

On the private host, check that the HTTP app answers at `127.0.0.1:8080`. Use a separate writable directory, substitute the actual gateway address, and enter the Connection Key when prompted.

```sh
rfrpc -s 192.168.1.3 -m 6000:8080
```

Registration writes `rfrpc.toml`. Start `rfrpc` from that directory next time. Test `curl -fsS http://192.168.1.3:6000/` from an allowed machine.

## Run as a Linux service

The DEB and RPM packages install binaries under `/usr/bin`. For a persistent service, use this [systemd template](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/examples/rfrp@.service) on a systemd host. For an archive installation, adjust `ExecStart` to the actual path. Run the [first startup](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start) interactively before switching to systemd. Stop that foreground process first.

Run the following from the directory containing the working TOML. The example assumes a new system user and **the automatically generated inline key**. For files such as `connection.key`, PEM files or plugin data, also deploy each referenced file with the required permissions. Use `role=rfrpc` on the private host.

```sh
role=rfrps
binary="/usr/bin/$role"  # Match ExecStart in the unit.
sudo useradd --system --user-group --home-dir "/var/lib/$role" --shell /usr/sbin/nologin "$role"
sudo install -d -o "$role" -g "$role" -m 0700 "/var/lib/$role"
sudo install -o "$role" -g "$role" -m 0600 "$role.toml" "/var/lib/$role/$role.toml"
curl -fsSLo rfrp@.service https://raw.githubusercontent.com/HuChengSheng/rfrp/v0.2.0/docs/examples/rfrp@.service
# Review the unit and adjust the binary path before installing.
sudo install -m 0644 rfrp@.service /etc/systemd/system/rfrp@.service
sudo -u "$role" "$binary" verify -c "/var/lib/$role/$role.toml"
sudo systemctl daemon-reload
sudo systemctl enable --now "rfrp@$role.service"
sudo journalctl -u "rfrp@$role.service" -n 50 --no-pager
```

Run the corresponding query on each host. For the client, use the same config path as the running service.

```sh
sudo -u rfrps /usr/bin/rfrps status
sudo -u rfrpc /usr/bin/rfrpc status -c /var/lib/rfrpc/rfrpc.toml
```

## Backup, upgrade and rollback

Stop clients before the gateway. Preserve both binaries or image tags, configuration directories, fragments, token files, TLS material and the Store. Save external paths and Docker volumes separately. Record the environment and credential helpers needed after restoration.

The following Linux example assumes a `gateway/` directory. Run as the service user on private encrypted storage. The copied files contain unencrypted credentials. Verify a fresh copy before changing the live directory.

```sh
(
  set -eu
  umask 077
  snapshot=$(mktemp -d ./rfrp-snapshot.XXXXXXXX)
  cp -a gateway "$snapshot/gateway"
  diff -qr --no-dereference gateway "$snapshot/gateway"
  restore=$(mktemp -d ./rfrp-restore.XXXXXXXX)
  cp -a "$snapshot/gateway" "$restore/gateway"
  rfrps verify -c "$restore/gateway/rfrps.toml"
  printf 'Snapshot %s\nVerified copy %s\n' "$snapshot" "$restore"
)
```

**Older encrypted archives** require the original `rfrp-backup` executable and its separate key. Keep them and verify restoration before upgrading. v0.2.0 no longer includes the utility.

- **Native mode.** Upgrade both roles in one window. Remove gateway `transport.compression`, client `dynamic_compression` and service `compressible` if present. Set `compression = "off"` on services that must remain uncompressed. The new default is `auto`. You can retain the v0.1.1 Connection Key.

- **[frp mode](https://github.com/HuChengSheng/rfrp/blob/v0.2.0/docs/frp.md).** Replace one side at a time and retain the frp files. Remove `auth.oidc.insecureSkipVerify = true`. Use HTTPS and set `auth.oidc.trustedCaFile` for a private identity provider CA.

- **Check or revert.** Verify each file with the new binary. Start the gateway first, then the clients. Check `rfrps proxies` and a real request. If a native upgrade fails, stop both ends, restore the previous binaries and matching configuration, and repeat the checks.

---

**Related guides**　[Docker and Compose](https://github.com/HuChengSheng/rfrp/wiki/Docker) · [Quick start](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start) · [Deployment security checklist](https://github.com/HuChengSheng/rfrp/wiki/Security)
