# macOS 安装与权限设置指南（Apple Silicon）

## 1. 系统要求与下载

- **系统要求**：macOS 13.0 Ventura 及以上版本（Apple Silicon M1 / M2 / M3 / M4）
  > 注：GG远程 macOS 版采用原生 ScreenCaptureKit 屏幕流采集与 VideoToolbox 硬件编解码引擎，最低系统要求为 macOS 13.0。
- **国内高速直链**：[https://s3.inping.com/ggremote/desktop/GGRemote_0.4.9_aarch64.dmg](https://s3.inping.com/ggremote/desktop/GGRemote_0.4.9_aarch64.dmg)
- **全球 CDN 加速**：[https://downapp.zippdesk.com/ggremote/desktop/GGRemote_0.4.9_aarch64.dmg](https://downapp.zippdesk.com/ggremote/desktop/GGRemote_0.4.9_aarch64.dmg)
- **官网源站直链**：[https://yachihu.cn/releases/desktop/GGRemote_0.4.9_aarch64.dmg](https://yachihu.cn/releases/desktop/GGRemote_0.4.9_aarch64.dmg)
- **GitHub Releases**：[https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.4.9/GGRemote_0.4.9_aarch64.dmg](https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.4.9/GGRemote_0.4.9_aarch64.dmg)

在终端（Terminal）校验 SHA-256 与 Apple 公证签名：

```bash
shasum -a 256 GGRemote_0.4.9_aarch64.dmg
# 预期: 4fb03b051a027ab10d5377ef637a6afbef2a244532c8f9feee3b67b6e7ed1a8f

spctl --assess --type open --context context:primary-signature -v GGRemote_0.4.9_aarch64.dmg
# 应输出: accepted / source=Notarized Developer ID
```

## 2. 安装步骤

1. 双击打开 `GGRemote_0.4.9_aarch64.dmg`，将 **GG远程.app** 拖入 **Applications（应用程序）** 文件夹。
2. 在「应用程序」或聚焦搜索中打开 **GG远程**。

## 3. 必需系统权限（作为被控端时）

为了允许远程设备观看屏幕并操控鼠标键盘，请在 **系统设置 → 隐私与安全性** 中授权以下两项：

1. **屏幕与系统音频录制（Screen Recording）**：勾选 **GG远程**（用于 ScreenCaptureKit 高帧率画面采集）。
2. **辅助功能（Accessibility）**：勾选 **GG远程**（用于接收远程键鼠控制指令）。

> 提示：若仅作为主控端控制其他 Windows/Mac 电脑，可按需只安装运行，无需等待被控权限。
