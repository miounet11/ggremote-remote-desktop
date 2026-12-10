<div align="center">

<img src="assets/icon-512.png" alt="GGRemote Logo" width="108" />

# GGRemote (GG远程) — Free Low-Latency 4K Cross-Platform Remote Desktop

**Direct P2P First · End-to-End Encrypted · Windows / macOS / Android · Zero Ads**

[![Desktop](https://img.shields.io/badge/Desktop-v0.4.13-2563eb?style=flat-square)](https://github.com/miounet11/ggremote-remote-desktop/releases/latest)
[![Android](https://img.shields.io/badge/Android-v0.4.10-16a34a?style=flat-square)](https://github.com/miounet11/ggremote-remote-desktop/releases/latest)
[![iOS](https://img.shields.io/badge/iOS-v0.4.10_TestFlight-0284c7?style=flat-square)](https://testflight.apple.com/join/jJmnGWFp)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Android%20%7C%20iOS-0f172a?style=flat-square)](#official-downloads)
[![E2EE](https://img.shields.io/badge/Security-End--to--End%20Encrypted-7c3aed?style=flat-square)](docs/security.md)
[![Website](https://img.shields.io/badge/Website-yachihu.cn-0284c7?style=flat-square)](https://yachihu.cn/)

[简体中文](README.md) | [English](README.en.md) · [Downloads](#official-downloads) · [Changelog](CHANGELOG.md) · [FAQ](docs/faq.md) · [Security](docs/security.md)

<br />

<img src="assets/ui-hero-showcase.webp" alt="GGRemote Cross-Platform Remote Desktop Preview" width="880" />

</div>

> **Notice**: This repository is the official **GGRemote (GG远程)** binary distribution and documentation hub. It hosts signed official installers, SHA-256 checksums, release notes, user guides, and issue tracking (no application or server source code is published here).

---

## Official Downloads

Four official mirrors are available — all serving identical, code-signed packages:
1. **China Direct (`s3.inping.com`)** — High-bandwidth direct mirror for Mainland China
2. **Global CDN (`downapp.zippdesk.com`)** — Global edge CDN mirror
3. **Official Origin (`yachihu.cn`)** — Primary website mirror
4. **GitHub Releases** — Global archive & checksums

| Platform | Latest | Requirements | Size | Download Links | Verification |
| :--- | :---: | :--- | :---: | :--- | :--- |
| **Windows (x64)** | `v0.4.11` | Windows 10 / 11 (64-bit, self-contained runtime) | `299.9 MB` (`314,449,968` B) | [China Direct](https://s3.inping.com/ggremote/desktop/GGRemote_0.4.11_x64-setup.exe) · [Global CDN](https://downapp.zippdesk.com/ggremote/desktop/GGRemote_0.4.11_x64-setup.exe) · [Official](https://yachihu.cn/releases/desktop/GGRemote_0.4.11_x64-setup.exe) · [GitHub](https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.4.11/GGRemote_0.4.11_x64-setup.exe) | EV Dual-Signed (DigiCert Timestamp) · [SHA-256](CHECKSUMS.txt) |
| **macOS (Apple Silicon)** | `v0.4.13` | macOS 13.0 Ventura or later (M1–M4) | `21.5 MB` (`22,499,114` B) | [China Direct](https://s3.inping.com/ggremote/desktop/GGRemote_0.4.13_aarch64.dmg) · [Global CDN](https://downapp.zippdesk.com/ggremote/desktop/GGRemote_0.4.13_aarch64.dmg) · [Official](https://yachihu.cn/releases/desktop/GGRemote_0.4.13_aarch64.dmg) · [GitHub](https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.4.13/GGRemote_0.4.13_aarch64.dmg) | Apple Developer ID + Notarized & Stapled · [SHA-256](CHECKSUMS.txt) |
| **Android (ARM64)** | `v0.4.10` | Android 8.0+ (Chrome 79+ WebView compatible) | `10.0 MB` (`10,435,106` B) | [China Direct](https://s3.inping.com/ggremote/mobile/GGRemote-android-0.4.10.apk) · [Global CDN](https://downapp.zippdesk.com/ggremote/mobile/GGRemote-android-0.4.10.apk) · [Official](https://yachihu.cn/releases/GGRemote-android.apk) · [GitHub](https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.4.10/GGRemote-android.apk) | APK v2 + v3 Signed · 16 KiB Aligned · [SHA-256](CHECKSUMS.txt) |
| **iOS / iPadOS** | `v0.4.10` | iOS / iPadOS 13.0+ | In Apple Review | [TestFlight Beta](https://testflight.apple.com/join/jJmnGWFp) · [App Store](https://apps.apple.com/app/id6798157639) | Apple Official Distribution · [Guide](https://yachihu.cn/releases/ios-guide.html) |

---

## Key Features

- **Hardware-Accelerated 4K Low-Latency Streaming**: Uses MediaFoundation DXGI zero-copy encode and DXVA hardware decode on Windows, VideoToolbox and `AVSampleBufferDisplayLayer` on macOS, and WebCodecs / H.264 on Android.
- **P2P Direct Connection First**: WebRTC/ICE NAT traversal establishes direct peer-to-peer links whenever possible, automatically falling back to relay only behind strict symmetric NATs and probing back to P2P on recovery.
- **End-to-End Encryption & Privacy Screen**: Encrypted signaling and media transport with host privacy black-screen mode and safety-code verification.
- **Mobile Control PC (Android → Windows / macOS)**: Touchpad and direct-touch modes, shortcut bar, soft keyboard, and wide compatibility down to Android 8 WebView Chrome 79+.
- **Cross-Platform Multi-Monitor & Multi-GPU Support**: Per-adapter DXGI capture on multi-GPU Windows laptops and seamless multi-display switching.
- **File Transfer, Clipboard Sync, Remote Terminal (SSH) & Wake-on-LAN**: Built-in productivity tools for remote work and IT support.
- **Free During Open Beta & Zero Ads**: Clean interface with no ad banners or commercial nag popups.

---

## Alternative To

GGRemote is built for users looking for a lightweight, P2P-first, ad-free remote desktop and remote control alternative to **TeamViewer**, **AnyDesk**, **ToDesk**, **Sunlogin (向日葵)**, **Parsec**, and **RustDesk** across **Windows**, **macOS**, and **Android**.

---

## SHA-256 Checksum Verification

See [CHECKSUMS.txt](CHECKSUMS.txt) for full hashes and certificate fingerprints.

```powershell
# Windows (PowerShell)
Get-FileHash .\GGRemote_0.4.9_x64-setup.exe -Algorithm SHA256
# Expected: dbe97b68d44a3a10de83e586f1c452fdb21056a4986c39f71b66f23c5aaa5f45
```

```bash
# macOS / Linux
shasum -a 256 GGRemote_0.4.9_aarch64.dmg
# Expected: 4fb03b051a027ab10d5377ef637a6afbef2a244532c8f9feee3b67b6e7ed1a8f

shasum -a 256 GGRemote-android.apk
# Expected: 7ec22f08be2dcccde8be3ba0cf4603adb33e9b8bc9dde0e2438afbdf3bb425a1
```

---

## Documentation & Support

- [Windows Installation Guide](docs/install-windows.md)
- [macOS Installation & Notarization Guide](docs/install-macos.md)
- [Android Installation & Legacy Device Guide](docs/install-android.md)
- [Frequently Asked Questions (FAQ)](docs/faq.md)
- [Security & Code Signing](docs/security.md)
- [Remote Desktop Selection Guide](docs/remote-desktop-guide.md)
- [Release Changelog](CHANGELOG.md)
- **Official Website**: [https://yachihu.cn/](https://yachihu.cn/) · **Support**: `support@yachihu.cn` · **Bug Reports**: [GitHub Issues](https://github.com/miounet11/ggremote-remote-desktop/issues)

Copyright © 2026 Kunshan Xingwang Shuke Network Technology Co., Ltd. (昆山星网数科网络科技有限公司). All rights reserved.
