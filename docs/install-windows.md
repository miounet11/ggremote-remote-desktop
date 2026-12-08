# Windows 安装与硬件加速说明（Windows 10 / 11）

## 1. 下载与完整性校验

请从以下任意官方渠道下载 `GGRemote_0.4.9_x64-setup.exe`（`299.8 MB`，已内置 WebView2 运行时与静态 C++ 运行库，无需额外安装组件）：

- **国内高速直链**：[https://s3.inping.com/ggremote/desktop/GGRemote_0.4.9_x64-setup.exe](https://s3.inping.com/ggremote/desktop/GGRemote_0.4.9_x64-setup.exe)
- **全球 CDN 加速**：[https://downapp.zippdesk.com/ggremote/desktop/GGRemote_0.4.9_x64-setup.exe](https://downapp.zippdesk.com/ggremote/desktop/GGRemote_0.4.9_x64-setup.exe)
- **官网源站直链**：[https://yachihu.cn/releases/desktop/GGRemote_0.4.9_x64-setup.exe](https://yachihu.cn/releases/desktop/GGRemote_0.4.9_x64-setup.exe)
- **GitHub Releases**：[https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.4.9/GGRemote_0.4.9_x64-setup.exe](https://github.com/miounet11/ggremote-remote-desktop/releases/download/v0.4.9/GGRemote_0.4.9_x64-setup.exe)

在 PowerShell 中验证 SHA-256 与 EV 数字签名：

```powershell
Get-FileHash .\GGRemote_0.4.9_x64-setup.exe -Algorithm SHA256
# 预期: dbe97b68d44a3a10de83e586f1c452fdb21056a4986c39f71b66f23c5aaa5f45

Get-AuthenticodeSignature .\GGRemote_0.4.9_x64-setup.exe
# Status 应为 Valid，SignerCertificate 发布者为 Kunshan Xingwang Shuke Network Technology Co., Ltd.
```

## 2. 安装与无人值守配置

1. 双击运行 `GGRemote_0.4.9_x64-setup.exe`，按提示完成安装（默认以本机安装模式写入服务支持无人值守）。
2. 登录同一账号后，在设备设置中可开启 **「开机自启」** 与 **「无人值守访问」**，以便在锁屏或注销前远程连入。
3. 公共或办公场景建议开启 **「安全码验证」** 或在会话工具栏按需启用 **「防窥黑屏」**。

## 3. 多显卡笔记本与硬件加速说明（v0.4.9 优化）

- **多 GPU DXGI 按适配器采集**：当外接显示器接入独立显卡或核显时，GG远程会自动按对应显卡适配器创建 DXGI 采集会话，避免跨卡采集黑屏。
- **MediaFoundation 硬编硬解**：作为被控端或主控端时，优先启用系统 GPU 硬件加速（支持 DXVA 硬件解码与低延迟 H.264 编码）；若遇到驱动异常，会自动平滑回退软件管线确保画面不断流。

## 4. 防火墙与 P2P 直连建议

- 首次启动若弹出 **Windows Defender 防火墙** 提示，请勾选 **专用网络 / 公用网络** 允许访问，以便正常进行 UDP NAT 穿透建立 P2P 直连。
