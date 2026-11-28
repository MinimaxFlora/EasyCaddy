<!-- markdownlint-disable MD033 MD041 -->

<p align="center">
  <a href="https://caddyserver.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/caddy-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/caddy-light.svg">
      <img src="assets/caddy-light.svg" alt="Caddy" width="550">
    </picture>
  </a>
</p>

<h3 align="center">EasyCaddy — Unofficial Caddy builds with curated plugins</h3>

<p align="center">
  <a href="https://github.com/MinimaxFlora/EasyCaddy/actions/workflows/build.yml"><img src="https://github.com/MinimaxFlora/EasyCaddy/actions/workflows/build.yml/badge.svg?branch=master" alt="Build Caddy with plugins"></a>
  <a href="https://img.shields.io/github/v/release/MinimaxFlora/EasyCaddy"><img src="https://img.shields.io/github/v/release/MinimaxFlora/EasyCaddy" alt="Latest release"></a>
  <a href="https://caddy.tatalvpai.vip"><img src="https://img.shields.io/badge/APT-caddy.tatalvpai.vip-3d6b50" alt="APT repository"></a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README_ZH.md">简体中文</a> ·
  <a href="README_JA.md">日本語</a> ·
  <a href="README_KR.md">한국어</a>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#included-modules">Modules</a> ·
  <a href="#supported-architectures">Architectures</a> ·
  <a href="#build-and-release">Build</a> ·
  <a href="#security-and-trust">Security</a>
</p>

> **Unofficial distribution.** EasyCaddy is an independent build and is not affiliated with, sponsored by, or endorsed by the Caddy project. Caddy and its logo are trademarks of their respective owner.

EasyCaddy builds upstream [Caddy](https://github.com/caddyserver/caddy) with a curated collection of third-party modules, packages the result as Debian `.deb` packages, and publishes them through a signed APT repository:

**[https://caddy.tatalvpai.vip](https://caddy.tatalvpai.vip)**

The goal is simple: make useful Caddy modules available in a convenient, consistently packaged build, without asking users to compile Caddy themselves.

## Highlights

- **Upstream-based:** builds from an official Caddy release tag; EasyCaddy does not maintain a fork of Caddy.
- **Pinned modules:** plugin versions are explicitly recorded in [`config/plugins.lock.json`](config/plugins.lock.json), rather than tracking floating branches.
- **Multi-architecture:** produces Linux binaries and Debian packages for eight architectures.
- **APT distribution:** provides a signed repository, package indexes, and an installation script.
- **Traceable releases:** publishes SHA-256 checksums, build information, the plugin lock file, toolchain metadata, build matrix, and a CycloneDX SBOM.
- **Automated maintenance:** checks upstream for a new stable release every Monday, with a manual build option.
- **Careful packaging:** repacks the matching upstream Debian package and applies the packaging fixes maintained by this project.

## Installation

### One-command installation

On a supported Debian or Ubuntu system:

```bash
curl -fsSL https://caddy.tatalvpai.vip/install.sh | sudo bash
```

The installer:

1. Checks the operating system and Debian package architecture.
2. Downloads the repository public key and verifies its full fingerprint.
3. Adds the EasyCaddy APT source and package pin.
4. Disables detected official Caddy APT sources to avoid selecting a same-version package from the wrong repository.
5. Installs or reinstalls Caddy, checks the expected modules, validates the Caddyfile when present, and attempts to start the systemd service.

Preview the changes without modifying the system:

```bash
curl -fsSL https://caddy.tatalvpai.vip/install.sh | sudo bash -s -- --dry-run
```

### Manual APT setup

If you prefer to configure APT yourself:

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg

curl -fsSL https://caddy.tatalvpai.vip/public.key \
  | sudo gpg --dearmor -o /usr/share/keyrings/easycaddy-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/easycaddy-archive-keyring.gpg] https://caddy.tatalvpai.vip/ ./" \
  | sudo tee /etc/apt/sources.list.d/easycaddy.list

printf 'Package: caddy\nPin: origin "caddy.tatalvpai.vip"\nPin-Priority: 1001\n' \
  | sudo tee /etc/apt/preferences.d/easycaddy

sudo chmod 0644 /usr/share/keyrings/easycaddy-archive-keyring.gpg
sudo chmod 0644 /etc/apt/sources.list.d/easycaddy.list
sudo apt update
sudo apt install --reinstall caddy
```

Before trusting the key, verify its fingerprint independently:

```bash
curl -fsSL https://caddy.tatalvpai.vip/public.key | gpg --show-keys
```

Expected fingerprint:

```text
5D07 1390 261F C2DE BE57  7C7B 129D C816 26FF 07EE
EasyCaddy Repository <easycaddy@users.noreply.github.com>
```

The package name and version intentionally match upstream Caddy. Therefore, if the same version is already installed, a normal `apt install caddy` may report that it is already up to date. The `--reinstall` option makes APT install the package from the pinned EasyCaddy source.

> **Important:** Do not keep the official Caddy APT source enabled alongside EasyCaddy. Both repositories publish a package named `caddy` with the same upstream version. The installer detects and disables official Caddy sources; if you configure APT manually, disable them yourself and keep the EasyCaddy pin in place.

### Verify the installation

```bash
caddy version
caddy list-modules
```

To quickly check the additional modules:

```bash
caddy list-modules | grep -E 'dns.providers|rate_limit|security|layer4|dynamic_dns|webdav|cache|geoip2|cloudflare'
```

### Upgrade

```bash
sudo apt update
sudo apt install --only-upgrade caddy
apt-cache policy caddy
```

Do **not** use `caddy upgrade`: that command downloads an upstream binary and can overwrite the EasyCaddy binary, removing its additional modules. Use APT to update the package.

The APT site retains the three most recent releases. Older packages remain available as assets in their corresponding [GitHub Releases](https://github.com/MinimaxFlora/EasyCaddy/releases).

## Included modules

The module set is intentionally curated. Versions and metadata are maintained in [`config/plugins.lock.json`](config/plugins.lock.json).

| Module | What it adds |
| --- | --- |
| [caddy-dns/cloudflare](https://github.com/caddy-dns/cloudflare) | Cloudflare DNS-01 challenge provider |
| [caddy-dns/alidns](https://github.com/caddy-dns/alidns) | Alibaba Cloud DNS-01 challenge provider |
| [caddy-dns/tencentcloud](https://github.com/caddy-dns/tencentcloud) | Tencent Cloud DNSPod DNS-01 challenge provider |
| [mholt/caddy-ratelimit](https://github.com/mholt/caddy-ratelimit) | Request rate limiting |
| [greenpau/caddy-security](https://github.com/greenpau/caddy-security) | Authentication, authorization, MFA, and OAuth/OIDC portal |
| [mholt/caddy-l4](https://github.com/mholt/caddy-l4) | Layer 4 TCP/UDP proxying and SNI routing |
| [mholt/caddy-dynamicdns](https://github.com/mholt/caddy-dynamicdns) | Dynamic DNS updates |
| [mholt/caddy-webdav](https://github.com/mholt/caddy-webdav) | WebDAV file serving |
| [caddyserver/cache-handler](https://github.com/caddyserver/cache-handler) | HTTP response caching |
| [zhangjiayin/caddy-geoip2](https://github.com/zhangjiayin/caddy-geoip2) | GeoIP2-based matchers |
| [WeidiDeng/caddy-cloudflare-ip](https://github.com/WeidiDeng/caddy-cloudflare-ip) | Restore the client IP address from Cloudflare headers |

The lock file records each module's version, purpose, upstream URL, license, maintenance status, Caddy compatibility note, and smoke-test module identifiers. CI checks that the expected modules are present in the built binary.

Some modules require external configuration or data. For example, `caddy-geoip2` requires a MaxMind GeoIP2/GeoLite2 database, and DNS providers require credentials for the corresponding DNS service. Refer to each module's upstream documentation before enabling it.

## Supported architectures

EasyCaddy builds the following Linux targets:

| Architecture | Release assets | APT repository |
| --- | :---: | :---: |
| x86-64 (`amd64`) | ✓ | ✓ |
| ARM64 (`arm64`) | ✓ | ✓ |
| ARMv7 (`armv7`) | ✓ | ✓ |
| ARMv6 (`armv6`) | ✓ | — |
| ARMv5 (`armv5`) | ✓ | ✓ |
| PowerPC 64-bit LE (`ppc64le`) | ✓ | ✓ |
| RISC-V 64-bit (`riscv64`) | ✓ | ✓ |
| IBM Z (`s390x`) | ✓ | ✓ |

**Why is ARMv6 not in APT?** Upstream Debian package metadata labels both ARMv6 and ARMv7 as `armhf`. A single APT index cannot safely distinguish two packages with the same package name, version, and Debian architecture. The ARMv6 `.deb` and `.tar.gz` are therefore published as GitHub Release assets only. The APT `armhf` package is the ARMv7 build.

### Compatibility status

Runtime verification is intentionally distinguished from cross-compilation:

- **Runtime verified:** Debian GNU/Linux 13 on `amd64` — APT installation, package reinstall, module loading, systemd startup, and an HTTP smoke test.
- **Build/package checked:** Ubuntu 26.04 on the GitHub Actions runner.
- **Not runtime verified:** all other architectures and other Debian/Ubuntu releases.

See [`docs/COMPATIBILITY.md`](docs/COMPATIBILITY.md) for the maintained compatibility record. A successful cross-build does not guarantee that a binary has been tested on the corresponding hardware.

## Build and release

The build is automated with GitHub Actions.

1. The workflow resolves the latest stable upstream Caddy release, or uses the tag supplied through `workflow_dispatch`.
2. The architecture matrix is read from [`config/build-matrix.json`](config/build-matrix.json).
3. [`xcaddy`](https://github.com/caddyserver/xcaddy) builds Caddy with the exact module versions in `config/plugins.lock.json`.
4. The packaging script downloads the matching official Caddy `.deb`, verifies its upstream SHA-512 checksum, replaces the Caddy binary, applies packaging fixes, and rebuilds the package.
5. CI inspects the package, verifies module presence, validates a sample Caddyfile, and runs the available packaging checks.
6. The release job publishes Debian packages, standalone tarballs, SHA-256 checksums, build information, the module/toolchain/matrix metadata, and a CycloneDX SBOM.
7. The APT repository job creates package indexes, signs repository metadata, and deploys the site to GitHub Pages.

### Trigger a build manually

Open **Actions → Build Caddy with plugins → Run workflow**.

Available inputs:

- `upstream_version`: an upstream stable tag such as `v2.11.9`. Leave empty to resolve the latest stable release.
- `force`: rebuild and overwrite an existing release with the same tag.

Scheduled builds run every Monday at 03:00 UTC. A scheduled check skips a release that already exists unless a manual run requests `force`.

### Repository layout

```text
config/
  build-matrix.json       Linux targets and APT architecture policy
  plugins.lock.json       Pinned third-party modules and metadata
  toolchain.json          Pinned Go, xcaddy, and Syft versions

.github/
  workflows/
    build.yml             Build, release, and Pages deployment
    ci.yml                Pull-request checks
  scripts/
    make-deb.sh           Repack the upstream Debian package
    make-apt-repo.sh      Generate and sign the APT repository
    ci/                   Build, package, configuration, and site checks

pages/
  index.html              Project website
  install.sh              Installer
  uninstall.sh            Uninstaller and restore helper
  diagnose.sh             Read-only diagnostic script
  assets/                 Website styles, scripts, icons, and images

assets/                   README logo assets
docs/                     Compatibility and audit notes
README.md                 English documentation
README_ZH.md              Simplified Chinese documentation
README_JA.md              Japanese documentation
README_KR.md              Korean documentation
```

## Security and trust

### APT repository signing

The APT repository metadata is signed with a dedicated EasyCaddy GPG key. The installer verifies the downloaded public key against the fingerprint shown above before adding the repository.

The public key is published at:

- [Public key](https://caddy.tatalvpai.vip/public.key)
- [APT repository](https://caddy.tatalvpai.vip)

Never install a repository key solely because it was downloaded over HTTPS. Compare its fingerprint with a value obtained through a trusted, independent channel.

### Build provenance

GitHub Releases include checksums, build metadata, the exact plugin lock file, toolchain and architecture configuration, and a CycloneDX SBOM for the amd64 binary. These files help users inspect what was built and which dependencies were included.

### Installer and uninstaller

The installer backs up files it changes and supports `--dry-run`. The uninstaller removes the EasyCaddy APT source, pin, and keyring, and restores backed-up source files when available.

Default uninstall preserves Caddy configuration, certificates, logs, and site data. Purging configuration is an explicit destructive action and requires both `--purge` and `--yes`.

Run the uninstaller:

```bash
curl -fsSL https://caddy.tatalvpai.vip/uninstall.sh | sudo bash
```

Keep the package but remove EasyCaddy's APT configuration:

```bash
curl -fsSL https://caddy.tatalvpai.vip/uninstall.sh | sudo bash -s -- --keep-package
```

Preview the operation:

```bash
curl -fsSL https://caddy.tatalvpai.vip/uninstall.sh | sudo bash -s -- --dry-run
```

### Read-only diagnosis

If installation or service startup fails, run:

```bash
curl -fsSL https://caddy.tatalvpai.vip/diagnose.sh | sudo bash
```

The diagnostic script reports system and package information, APT source and pin configuration, loaded modules, Caddyfile validation, systemd state, and recent logs. It does not modify the system. Review the output before sharing it publicly, as logs and configuration details may contain sensitive information.

## Limitations

- EasyCaddy is an unofficial third-party build. It is provided without warranty; validate it in your own environment before production use.
- A pinned module version that compiles and loads is not a guarantee that every feature combination is fully tested.
- Only Debian 13 on amd64 has completed the documented runtime verification. Other targets are cross-compiled and packaged, but not claimed as runtime-tested.
- GeoIP2 functionality requires you to provide and maintain your own database.
- The security portal adds dependencies, binary size, and build time.
- The Cloudflare real-IP module is marked as low-activity in the lock file. It is retained because it builds and loads with the verified Caddy version; evaluate its maintenance status before relying on it.
- Go builds may not be byte-for-byte reproducible across different toolchains or build environments. Release checksums and provenance are provided for verification.

## Contributing

Bug reports, module requests, documentation improvements, and pull requests are welcome.

Before submitting changes:

1. Read [`CONTRIBUTING.md`](CONTRIBUTING.md).
2. For plugin changes, update `config/plugins.lock.json` and review `THIRD_PARTY_NOTICES.md`.
3. Keep architecture and compatibility claims aligned with `config/build-matrix.json` and `docs/COMPATIBILITY.md`.
4. Run the relevant local checks and describe what was tested.

Useful links:

- [Caddy documentation](https://caddyserver.com/docs/)
- [Caddy source](https://github.com/caddyserver/caddy)
- [EasyCaddy releases](https://github.com/MinimaxFlora/EasyCaddy/releases)
- [APT repository](https://caddy.tatalvpai.vip)
- [Compatibility record](docs/COMPATIBILITY.md)
- [Security policy](SECURITY.md)
- [Support](SUPPORT.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

## License

EasyCaddy's repository is distributed under the license in [`LICENSE`](LICENSE). Third-party modules retain their respective licenses; see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

---

<p align="center">
  Made for people who want a little more out of Caddy.
</p>
