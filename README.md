<div align="center">

<img src="assets/icon-512.png" alt="GG远程 (GGRemote) Logo" width="108" />

# GG远程 (GGRemote) — 免费低延迟 4K 跨平台远程控制与远程桌面

**随时随地，如临本机 · P2P 直连优先 · 端到端加密 · 公开公测免费 · 零广告**

[![Version](https://img.shields.io/badge/Desktop-v0.5.19-2563eb?style=flat-square)](https://github.com/miounet11/ggremote-remote-desktop/releases/latest)
[![Android](https://img.shields.io/badge/Android-v0.5.19-16a34a?style=flat-square)](https://github.com/miounet11/ggremote-remote-desktop/releases/latest)
[![iOS](https://img.shields.io/badge/iOS-v0.5.19_TestFlight-0284c7?style=flat-square)](https://testflight.apple.com/join/jJmnGWFp)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Android%20%7C%20iOS-0f172a?style=flat-square)](#官方下载四线路)
[![P2P](https://img.shields.io/badge/Transport-P2P%20WebRTC%20%2B%20E2EE-7c3aed?style=flat-square)](docs/security.md)
[![Official Site](https://img.shields.io/badge/官网-www.ggremote.com-0284c7?style=flat-square)](https://www.ggremote.com/)

[简体中文](README.md) | [English](README.en.md) · [官方下载](#官方下载四线路) · [更新日志](CHANGELOG.md) · [常见问题 FAQ](docs/faq.md) · [安全说明](docs/security.md)

<br />

<img src="assets/ui-hero-showcase.webp" alt="GG远程 跨平台远程桌面与随屏工作台界面预览" width="880" />

</div>

> **仓库说明**：本仓库为 **GG远程 (GGRemote)** 官方发布与下载中心，仅提供经过官方代码签名的正式安装包下载、SHA-256 校验值、更新日志、使用文档与问题反馈（不含客户端与服务端源代码）。

---

## 官方下载（四线路）

提供四条官方镜像线路，文件字节与数字签名完全一致，可按网络环境任选其一：
1. **国内高速直链（`s3.inping.com`）**：中国大陆用户首选，高带宽直下；
2. **全球 CDN（`downapp.zippdesk.com`）**：海外及跨境网络高速加速；
3. **官网源站（`yachihu.cn`）**：官方主站直链备用；
4. **GitHub Releases**：开源平台全球分发与历史归档。

| 平台 | 最新版本 | 系统要求 | 安装包大小 | 官方下载（国内高速 / 全球 CDN / 官网源站 / GitHub） | 签名与校验 |
| :--- | :---: | :--- | :---: | :--- | :--- |
| **Windows (x64)** | `v0.5.19` | Windows 10 / 11 (64 位) | `18.1 MB` (`18,100,088` B) | [国内高速](https://s3.inping.com/ggremote/desktop/GGRemote_0.5.19_x64-setup.exe) · [全球 CDN](https://downapp.zippdesk.com/ggremote/desktop/GGRemote_0.5.19_x64-setup.exe) · [官网源站](https://yachihu.cn/releases/desktop/GGRemote_0.5.19_x64-setup.exe) · [GitHub](https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.5.19/GGRemote_0.5.19_x64-setup.exe) | 代码签名 · [校验](CHECKSUMS.txt) |
| **macOS (Apple Silicon)** | `v0.5.19` | macOS 13.0 Ventura 及以上 (M1 / M2 / M3 / M4) | `20.6 MB` (`20,572,583` B) | [国内高速](https://s3.inping.com/ggremote/desktop/GGRemote_0.5.19_aarch64.dmg) · [全球 CDN](https://downapp.zippdesk.com/ggremote/desktop/GGRemote_0.5.19_aarch64.dmg) · [官网源站](https://yachihu.cn/releases/desktop/GGRemote_0.5.19_aarch64.dmg) · [GitHub](https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.5.19/GGRemote_0.5.19_aarch64.dmg) | Apple Developer ID + 官方公证 · [校验](CHECKSUMS.txt) |
| **Android (ARM64)** | `v0.5.19` | Android 8.0 及以上 | `10.6 MB` (`10,562,082` B) | [国内高速](https://s3.inping.com/ggremote/mobile/GGRemote-android-0.5.19.apk) · [全球 CDN](https://downapp.zippdesk.com/ggremote/mobile/GGRemote-android-0.5.19.apk) · [官网源站](https://yachihu.cn/releases/mobile/GGRemote-android-0.5.19.apk) · [GitHub](https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.5.19/GGRemote-android-0.5.19.apk) | APK 签名 · [校验](CHECKSUMS.txt) |
| **iOS / iPadOS** | `v0.5.19` | iOS / iPadOS 13.0 及以上 | TestFlight | [TestFlight 安装](https://testflight.apple.com/join/jJmnGWFp) · [官网下载页](https://www.ggremote.com/download) | Apple 官方分发 |

### 包管理器一键安装（Homebrew / Scoop）

- **macOS (Apple Silicon · Homebrew)**：`brew tap miounet11/tap && brew install --cask miounet11/tap/ggremote`
- **Windows (x64 · Scoop)**：`scoop bucket add miounet11 https://github.com/miounet11/scoop-bucket && scoop install miounet11/ggremote`

- 官方网站：[https://www.ggremote.com/](https://www.ggremote.com/)
- 全量版本元数据清单：[releases/catalog.json](releases/catalog.json) · 在线状态页：[https://yachihu.cn/status.html](https://yachihu.cn/status.html)

---

## 产品界面预览

| 设备列表与在线状态 | 4K 远程桌面控制会话 |
| :---: | :---: |
| <img src="assets/app-shot-devices.webp" alt="GG远程 设备列表与连接管理" width="420" /> | <img src="assets/app-shot-session.webp" alt="GG远程 远程控制会话画面" width="420" /> |

| 手机端随屏工作台（Android） | 远程终端与 SSH | 端到端加密与防窥屏 |
| :---: | :---: | :---: |
| <img src="assets/app-shot-mobile-home.webp" alt="GG远程 手机控电脑界面" width="260" /> | <img src="assets/ui-bento-terminal.webp" alt="GG远程 远程终端 SSH" width="260" /> | <img src="assets/ui-bento-security.webp" alt="GG远程 端到端加密与防窥黑屏" width="260" /> |

---

## 核心功能亮点

- **4K 超清低延迟硬编硬解**：Windows 端优先采用 MediaFoundation DXGI 零拷贝硬编与 DXVA 硬件解码，macOS 端采用 VideoToolbox 硬编与 `AVSampleBufferDisplayLayer` 原生渲染，高帧率画面清晰不糊字。
- **P2P 直连优先，弱网智能中转**：基于 WebRTC / ICE NAT 穿透技术，同城、跨省乃至局域网环境优先建立点对点直连；仅在对称 NAT 或严苛防火墙下自动平滑切换中转线路，并在网络恢复时自动探针回切 P2P。
- **端到端加密与隐私防窥**：信令鉴权与媒体流加密传输，支持被控端防窥黑屏、安全码校验与设备独立授权，办公与私人主机远程操作更安心。
- **手机控电脑 & 随屏工作台**：安卓手机可随时随地远程控制 Windows 与 Mac，内置触摸板/直触双模式、组合快捷键栏、软键盘及虚拟摇杆。
- **跨平台多屏协同与双显卡兼容**：支持多显示器一键切换、高分屏 DPI 自适应，并针对双显卡笔记本多 GPU DXGI 采集场景做专项适配。
- **高速文件传输与剪贴板同步**：支持双向文件收发与跨设备文本剪贴板同步，无需第三方网盘中转。
- **远程终端 / SSH 与远程开机（WoL）**：桌面端与移动端支持直连远程命令行终端与局域网 Wake-on-LAN 唤醒。
- **公开公测免费、零广告**：无开屏广告、无弹窗诱导，个人远程办公与运维开箱即用。

---

## 适用场景（跨平台远程连接）

- **远程办公 / 居家办公**：在家使用 Mac 或笔记本远程连接公司 Windows 台式机，继续未完成的代码编译、文档与内部系统操作。
- **手机远程控制电脑（安卓控 Win / Mac）**：出门在外用 Android 手机临时应急处理电脑文件、重启服务或查看后台状态，兼容 Android 8–15 各代机型。
- **Mac 远程 Windows / Windows 远程 Mac**：双系统创作者与开发者无需切换键鼠，一套桌面端无缝互控。
- **IT 运维与远程协助**：配合无人值守、开机自启与远程终端，快速排查亲友或团队设备故障。
- **高分屏设计与审图**：支持清晰度与码率档位调节，文字锐利、色彩准确。

---

## 常见远程桌面软件对比参考

以下对比仅作选型参考（以各产品官网最新公开政策与版本特性为准）：

| 对比维度 | **GG远程 (GGRemote)** | ToDesk / 向日葵 | TeamViewer / AnyDesk | Parsec | RustDesk |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **当前定位** | 跨平台轻量高帧率远控（公测免费） | 国内商业远控软件 | 海外商业远控软件 | 低延迟游戏/串流向 | 开源可自建远控 |
| **费用与广告** | **公测免费 · 零广告** | 免费版有带宽/设备/时长或广告差异 | 个人易触发商用判定弹窗 | 免费基础版 + 付费 Pro | 开源免费，公网中继需自建或付费 |
| **P2P 直连与中转** | P2P 直连优先 + 自动回切 + 大陆低延迟中继 | 商业中继 + P2P | 国际线路（国内直连体验受网络环境影响） | P2P / 串流为主 | 依赖官方或自建 ID/中继服务器 |
| **端到端加密** | 支持（含防窥黑屏） | 支持 | 支持 | 传输加密 | 支持 |
| **手机控电脑** | 支持（含老旧安卓 WebView 兼容优化） | 支持 | 支持 | 仅部分桌面/有限支持 | 支持 |
| **远程终端 / WoL** | 内置远程终端 SSH & WoL | 部分付费功能 | 部分版本支持 | 无 | 支持 WoL |

---

## 快速安装与 SHA-256 校验指引

下载安装包后，建议核对 SHA-256 哈希值（完整清单见 [CHECKSUMS.txt](CHECKSUMS.txt)）：

- **Windows（PowerShell）**：
  ```powershell
  Get-FileHash .\GGRemote_0.4.10_x64-setup.exe -Algorithm SHA256
  # 预期值: 34808323f4aa91679b9fa03b6c2f2c5ff051e69014f657fe35a421911721d42d
  ```
- **macOS（Terminal）**：
  ```bash
  shasum -a 256 GGRemote_0.4.10_aarch64.dmg
  # 预期值: 0d45f0b10e7b2877cf7b02be5914dd2fda132f3e7ae8b77177feb53dd920cda8
  ```
- **Android**：
  ```bash
  shasum -a 256 GGRemote-android.apk
  # 预期值: 3f33a7fbf003b2cc23988d97f57f939d5af40ae4570e5ef8789f506b59064743
  ```

详细安装与权限授予步骤请查看分平台教程：
- [Windows 安装与多显卡/硬件加速说明](docs/install-windows.md)
- [macOS 安装与屏幕录制/公证校验说明](docs/install-macos.md)
- [Android 安装与老机型 WebView 兼容说明](docs/install-android.md)

---

## 文档导航与精选 FAQ

- [完整常见问题解答 (FAQ)](docs/faq.md)
- [安全架构、代码签名与隐私政策说明](docs/security.md)
- [跨平台远程桌面选型与切换指南](docs/remote-desktop-guide.md)
- [完整版本更新日志 (CHANGELOG)](CHANGELOG.md)

**精选问答：**
1. **GG远程收费吗？有广告吗？** —— 目前处于公开公测阶段，免费使用且客户端无广告。
2. **连接会优先走 P2P 直连吗？** —— 会。系统优先尝试 P2P NAT 穿透直连，仅在无法穿透时自动切入低延迟中继，并在条件改善后自动探测回切 P2P。
3. **老版本安卓手机可以装吗？** —— 支持 Android 8.0 及以上系统，`v0.4.8` 起专门针对 Chrome 79–99 内核老机型 WebView 做了语法、布局与 WebRTC 协商兼容修复。
4. **Windows 安装包为什么是 EV 双签名？** —— 经过微软认证的 EV 代码签名与 DigiCert 时间戳可验证安装包确实来自 **昆山星网数科网络科技有限公司** 且未被篡改，降低 SmartScreen 误报。

---

## 最新版本更新摘要

- **桌面端 `v0.4.9`（2026-12-08）**：新增 macOS VideoToolbox 2 秒编码超时自愈与 Intel Mac 原生渲染层位置查询；新增 Windows 多 GPU DXGI 按适配器池化采集、MediaFoundation DXVA/H.264 主控硬件解码，以及 `gg-rtc` 零拷贝异步 30fps 显示通道。
- **全平台 `v0.4.8`（2026-12-08）**：全面修复 Android 8–12（WebView Chrome 79–99）兼容性、SDP `video/rtx` 协商、已结束房间信令重连风暴及 Windows/macOS 跨版本互通。

查看完整记录：[CHANGELOG.md](CHANGELOG.md)

---

## 官方链接、问题反馈与版权

- **官方网站**：[https://yachihu.cn/](https://yachihu.cn/)
- **官方下载页**：[https://yachihu.cn/download](https://yachihu.cn/download)
- **服务状态页**：[https://yachihu.cn/status.html](https://yachihu.cn/status.html)
- **隐私政策 / 服务条款**：[隐私政策](https://yachihu.cn/privacy.html) · [服务条款](https://yachihu.cn/terms.html)
- **客服与安全反馈邮箱**：`support@yachihu.cn`
- **Bug 反馈与功能建议**：请前往本仓库 [GitHub Issues](https://github.com/miounet11/ggremote-remote-desktop/issues) 提交

Copyright © 2026 昆山星网数科网络科技有限公司 (Kunshan Xingwang Shuke Network Technology Co., Ltd.). All rights reserved.
