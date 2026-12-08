# Android 安装与老版本机型兼容指南

## 1. 下载安装包

- **版本**：`v0.4.8`（`versionCode: 4008`，约 `10.0 MB`，支持 Android 8.0+ ARM64 设备，16 KiB 内存页对齐）
- **国内高速直链**：[https://s3.inping.com/ggremote/mobile/GGRemote-android-0.4.8.apk](https://s3.inping.com/ggremote/mobile/GGRemote-android-0.4.8.apk)
- **全球 CDN 加速**：[https://downapp.zippdesk.com/ggremote/mobile/GGRemote-android-0.4.8.apk](https://downapp.zippdesk.com/ggremote/mobile/GGRemote-android-0.4.8.apk)
- **官网源站直链**：[https://yachihu.cn/releases/GGRemote-android.apk](https://yachihu.cn/releases/GGRemote-android.apk)
- **GitHub Releases**：[https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.4.9/GGRemote-android.apk](https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.4.9/GGRemote-android.apk)

## 2. 校验安装包与签名

```bash
shasum -a 256 GGRemote-android.apk
# 预期: 3f33a7fbf003b2cc23988d97f57f939d5af40ae4570e5ef8789f506b59064743
```

APK v2+v3 签名证书 SHA-256 指纹：
`91913e69cbb4458e544e20393b23693a1431916e5d0923b610c822897100110b`

## 3. 安装步骤

1. 下载 `GGRemote-android.apk` 到手机。
2. 点击安装包，按系统提示允许「安装未知应用」后完成安装。

## 4. 老版本 Android（8–12）兼容性说明

自 `v0.4.8` 起，GG远程针对搭载较早系统 WebView（Chrome 79–99 内核）的 Android 手机做了专项兼容优化：
- 自动适配旧版 JS 语法与视口高度样式，避免白屏或弹窗错位；
- 修复旧内核 WebRTC `video/rtx` SDP 协商问题与 WebCodecs 解码兼容；
- 若在极少数特殊 ROM 上无法硬件解码，会自动切换到安全软解/渲染兜底通道保证画面可见。

## 5. 手机控电脑常用手势

- **触摸板模式 / 直触模式**：可在会话悬浮工具栏随时切换，适合大屏精准点击或日常滑动浏览。
- **快捷功能**：内置组合键（`Ctrl+C` / `Ctrl+V` / `Alt+Tab` / `Win` / `Cmd`）、中文软键盘及双向剪贴板同步。
