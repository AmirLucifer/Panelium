<p align="center">
  <img src="docs/media/panelium-login-header.svg" alt="Panelium login screen. One Panel To Free Them All! یک پنل برای آزادی همه ی آنها!" width="100%">
</p>

<p align="center">
  <a href="https://github.com/AmirLucifer/Panelium/releases/latest"><img src="https://img.shields.io/github/v/release/AmirLucifer/Panelium?label=release&amp;color=2276d2" alt="Latest Panelium release"></a>
  <img src="https://img.shields.io/badge/backend-Rust-9b4e29?logo=rust" alt="Rust backend">
  <img src="https://img.shields.io/badge/platform-Ubuntu%2026.04%20amd64-12365e?logo=ubuntu" alt="Ubuntu 26.04 amd64">
  <a href="#offline-installation"><img src="https://img.shields.io/badge/install-offline-137b72" alt="Offline installation available"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-526580" alt="MIT License"></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="README_FA.md">فارسی</a> ·
  <a href="#install-on-ubuntu-2604-amd64">Install</a> ·
  <a href="https://github.com/AmirLucifer/Panelium/releases">Releases</a> ·
  <a href="SECURITY.md">Security</a> · <a href="ACCESSIBILITY.md">Accessibility</a>
</p>

# Panelium

## Introduction

Panelium was built by an Iranian developer. **Everyone is free to use this project at any level.**

Panelium brings OpenVPN, WireGuard, V2Ray/Xray, L2TP/IPsec and SSTP into one administration panel. Administrators can manage accounts, quotas, active connections, routing and DNS policies. Users can access their own configurations and usage information on the subscription page.

## Install on Ubuntu 26.04 amd64

The published one-line installer below is pinned to its original release. For the current build, get both files from [the latest release](https://github.com/AmirLucifer/Panelium/releases/latest).

```sh
curl -fL --retry 3 -O https://github.com/AmirLucifer/Panelium/releases/download/v1.0.0/install.sh -O https://github.com/AmirLucifer/Panelium/releases/download/v1.0.0/panelium && chmod +x install.sh panelium && sudo bash install.sh
```

### Offline installation

1. Download `install.sh` and `panelium` from the same release on a connected machine.
2. Copy both files into the same directory on the Ubuntu server. The executable contains its installation payload.
3. From that directory, run `chmod +x install.sh panelium && sudo ./install.sh install`.

Each release also includes `SHA256SUMS` for verifying the two downloads. See [release notes](https://github.com/AmirLucifer/Panelium/releases) for version-specific changes.

## Project policies

- [MIT License](LICENSE) for Panelium-owned software and documentation
- [Third-party notices](THIRD_PARTY_NOTICES.md)
- [Security and vulnerability reporting](SECURITY.md)
- [Accessibility and feedback](ACCESSIBILITY.md)
