[Home](https://github.com/HuChengSheng/rfrp/wiki/Home) › Start › **Install, upgrade and roll back** · [简体中文](https://github.com/HuChengSheng/rfrp/wiki/安装与升级)

Install **`rfrps`** on your public server and **`rfrpc`** on your private machine. Keep both native endpoints on **v0.3.1**.

## 1. Prebuilt binaries (all platforms)

Download the archive for your OS and CPU from the [v0.3.1 release page](https://github.com/HuChengSheng/rfrp/releases/tag/v0.3.1) (every archive includes both `rfrps` and `rfrpc`):

- **Linux (`tar.gz`)**: `amd64` (`x86_64`), `arm64` (`aarch64`), `arm`, `arm_hf`, `riscv64`, `loong64`, `mips_hf`, `mipsle_hf`, `mips64`, `mips64le`
- **Windows (`zip`), macOS (`darwin`), FreeBSD, OpenBSD**: `amd64`, `arm64`
- **Android 9+ (`tar.gz`)**: `arm64`

**Linux / macOS**

Run in an empty directory. The script selects the package for these systems. For other Linux architectures, use the suffix from the list above. Set `role=rfrpc` on the private host or `role=rfrps` on the gateway.

| OS | Intel / AMD x86_64 | ARM64 |
|---|---|---|
| Linux | `linux_amd64` | `linux_arm64` |
| macOS | `darwin_amd64` | `darwin_arm64` (Apple Silicon) |

```sh
(
  set -eu
  role=rfrpc
  case "$(uname -s)-$(uname -m)" in
    Linux-x86_64) platform=linux_amd64 ;;
    Linux-aarch64|Linux-arm64) platform=linux_arm64 ;;
    Darwin-x86_64) platform=darwin_amd64 ;;
    Darwin-arm64) platform=darwin_arm64 ;;
    *) echo "Choose the archive for your platform manually" >&2; exit 1 ;;
  esac
  dir="rfrp_0.3.1_$platform"
  file="$dir.tar.gz"
  base=https://github.com/HuChengSheng/rfrp/releases/download/v0.3.1
  curl -fsSLo "$file" "$base/$file"
  curl -fsSLo sums.txt "$base/rfrp_sha256_checksums.txt"
  awk -v f="$file" '$2 == f {print; n++} END {if (n != 1) exit 1}' sums.txt > selected.sha256
  if command -v sha256sum >/dev/null 2>&1; then
    sha256sum -c selected.sha256
  else
    shasum -a 256 -c selected.sha256
  fi
  tar -xzf "$file"
  sudo mkdir -p /usr/local/bin
  sudo install -m 0755 "$dir/$role" "/usr/local/bin/$role"
)
```

**Windows PowerShell**

Use a new directory. Set `$arch` to `arm64` for Windows on ARM and `$role` to `rfrps` for the gateway. The script checks SHA-256 before extracting or running the program.

```powershell
$arch = "amd64"
$role = "rfrpc"
$base = "https://github.com/HuChengSheng/rfrp/releases/download/v0.3.1"
$dir = "rfrp_0.3.1_windows_$arch"
$file = "$dir.zip"
Invoke-WebRequest "$base/$file" -OutFile $file -ErrorAction Stop
Invoke-WebRequest "$base/rfrp_sha256_checksums.txt" -OutFile "sums.txt" -ErrorAction Stop
$hash = (Get-FileHash -Algorithm SHA256 -LiteralPath $file -ErrorAction Stop).Hash
$lines = [System.IO.File]::ReadAllLines((Resolve-Path -LiteralPath "sums.txt").Path)
if ($lines -notcontains "$hash  $file") { throw "SHA-256 verification failed for $file" }
Expand-Archive -LiteralPath $file -DestinationPath . -ErrorAction Stop
& ".\$dir\$role.exe" --version
```

## 2. Linux DEB / RPM & signed repositories (`x86_64`)

Install standalone packages:
- **Debian 12**: `sudo apt install ./rfrpc_0.3.1-1_amd64.deb` (or `rfrps_0.3.1-1_amd64.deb`)
- **Rocky Linux 9**: `sudo dnf install ./rfrpc-0.3.1-1.el9.x86_64.rpm` (or `rfrps-0.3.1-1.el9.x86_64.rpm`)

Or add the [signed repository](https://huchengsheng.github.io/rfrp/) (verify GPG fingerprint `D6CD 8E87 06D0 6A86 A64C 725B D13C C525 645B 23AD` first):

```sh
curl -fsSLo rfrp.asc https://huchengsheng.github.io/rfrp/rfrp.asc
gpg --show-keys --fingerprint rfrp.asc

# Debian 12 APT
sudo install -D -m 0644 rfrp.asc /etc/apt/keyrings/rfrp.asc
echo 'deb [arch=amd64 signed-by=/etc/apt/keyrings/rfrp.asc] https://huchengsheng.github.io/rfrp/apt bookworm main' | sudo tee /etc/apt/sources.list.d/rfrp.list
sudo apt update && sudo apt install rfrpc
```

(See the [usage guide](https://github.com/HuChengSheng/rfrp/blob/main/docs/usage.md#signed-linux-repositories) for the Rocky Linux 9 DNF `.repo` file.)

## 3. Build from source

```sh
git clone --branch v0.3.1 --depth 1 https://github.com/HuChengSheng/rfrp.git
cd rfrp
cargo build --locked --release --workspace --bins
```

## 4. Run under systemd on Linux

Run from the directory containing the verified configuration. Stop any foreground instance first. For an existing service account, skip `useradd`. Set `role=rfrps` for a gateway or `role=rfrpc` for a client. DEB/RPM installations use `/usr/bin`. Change `bindir` to `/usr/local/bin` for an archive install there. Roles on the same host share the unit template and binary directory.

The example installs the main TOML and its `connection.key` if present. Skip the key copy for inline credentials. For named accounts, TLS, includes or Store, install the referenced files with their original relative paths before verification. Use service-owned directories with mode `0700` and private files with mode `0600`. Check access to absolute paths as well.

```sh
role=rfrps
bindir=/usr/bin
dest="/var/lib/$role"
sudo useradd --system --user-group --home-dir "$dest" --shell /usr/sbin/nologin "$role"
sudo install -d -o "$role" -g "$role" -m 0700 "$dest"
sudo install -o "$role" -g "$role" -m 0600 "$role.toml" "$dest/$role.toml"
if [ -f connection.key ]; then
  sudo install -o "$role" -g "$role" -m 0600 connection.key "$dest/connection.key"
fi
```

Install any additional files now. In the same shell, verify as the service user before enabling the unit.

```sh
(
  set -eu
  sudo -u "$role" "$bindir/$role" verify -c "$dest/$role.toml"
  curl -fsSLo rfrp@.service https://raw.githubusercontent.com/HuChengSheng/rfrp/v0.3.1/docs/examples/rfrp@.service
  sed "s|^ExecStart=/usr/bin/|ExecStart=$bindir/|" rfrp@.service > rfrp@.local.service
  sudo install -m 0644 rfrp@.local.service /etc/systemd/system/rfrp@.service
  sudo systemctl daemon-reload
  sudo systemctl enable --now "rfrp@$role.service"
)
```

After the service starts, check the logs and status.

```sh
sudo journalctl -u "rfrp@$role.service" -n 50
if [ "$role" = rfrpc ]; then
  sudo -u "$role" "$bindir/$role" status -c "$dest/$role.toml"
else
  sudo -u "$role" "$bindir/$role" status
fi
```

## 5. Back up, upgrade & roll back

1. **Back up**: Stop the service and copy the entire config folder (`cp -a gateway gateway-backup`, including includes, keys, certs, and `routes.store`) plus the previous binaries.
2. **Upgrade**: Native v0.3.1 is not wire-compatible with v0.2.0 or v0.1.1—**upgrade the gateway and all native clients together** (validate with `verify -c`, start gateway first, then clients). `--mode frp` endpoints can be upgraded one at a time.
3. **Roll back**: Stop both new processes, restore the previous binaries and matching config directories, and start the gateway before the clients.

---

**Related**: [Quick start](https://github.com/HuChengSheng/rfrp/wiki/Quick-Start) · [Docker and Compose](https://github.com/HuChengSheng/rfrp/wiki/Docker) · [Deployment security checklist](https://github.com/HuChengSheng/rfrp/wiki/Security)
