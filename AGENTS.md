# VPN Bootstrap Scripts - AI Coding Instructions

## Overview

Bash scripts for bootstrapping VPN servers on fresh Linux VMs. Designed to be piped directly from a URL:

```bash
curl -sSL <URL>/bootstrap-outline.sh | bash
curl -sSL <URL>/bootstrap-open-vpn.sh | bash
```

## Scripts

- **`bootstrap-outline.sh`** – Installs prerequisites and clones/runs `docker-outline` (`make start`)
- **`bootstrap-open-vpn.sh`** – Installs prerequisites and clones/runs `docker-open-vpn` (`make start`)
- **`bootstrap-amnezia-wg.sh`** – Installs prerequisites and clones/runs `docker-amnezia-wg` (`make start`)
- **`bootstrap-sing-box.sh`** – Installs prerequisites and clones/runs `docker-sing-box` (`make start`)
- **`bootstrap-amnezia-wg-openwrt.sh`** – Installs AmneziaWG on OpenWrt routers (POSIX `sh`, not bash). Interface names **must** follow the `awg*` pattern (e.g. `awg0`, `awg1`) — required by `docker-sing-box` init script which scans for `awg*` interfaces to generate outbound configs.

**AmneziaWG protocol versions:** `bootstrap-amnezia-wg.sh` is image-agnostic. It deploys whatever `docker-amnezia-wg` pins (currently `amneziavpn/amneziawg-go:3.1.20260828`, run in 1.0-compatible mode). OpenWrt packages only support AWG 2.0, so routers can't use 3.x-only params. Details: `docker-amnezia-wg/docs/workflow-awg3-upgrade.md`.

The four bash scripts share the same structure and conventions. The OpenWrt script is a standalone POSIX sh installer with its own simpler logging.

## Conventions

- `set -euo pipefail` at the top
- All log functions (`log_info`, `log_success`, `log_warn`, `log_error`) write to stderr to avoid interfering with return values
- Colored output via ANSI escapes
- Supports both `apt` (Ubuntu/Debian) and `yum` (CentOS/RHEL) package managers
- Docker Compose plugin installed via package manager first, falls back to GitHub release binary
- Git clone attempts without token first; prompts for GitHub PAT on failure
- WSL2 detection via `/proc/version` or `$WSL_DISTRO_NAME` — warns user and asks to confirm before continuing

## Supported Environments

- Ubuntu/Debian Linux VMs (GCP, AWS, DigitalOcean, etc.)
- CentOS/RHEL, OpenWRT
- WSL2 (development/testing only — VPN not accessible externally)
