# 常见问题解答 (FAQ)

### 1. GG远程是免费的吗？有广告吗？
GG远程目前处于公开公测阶段，个人用户可**免费使用**，客户端内**零开屏广告、零弹窗诱导**。

### 2. 支持哪些操作系统跨平台互控？
目前正式支持 **Windows (x64)**、**macOS (Apple Silicon, macOS 13.0+)** 与 **Android (ARM64, Android 8.0+)** 互控，支持：
- Windows ⇄ Windows、macOS ⇄ Windows、macOS ⇄ macOS
- Android 手机控制 Windows / macOS

### 3. 连接时走 P2P 直连还是服务器中转？
GG远程采用 **P2P 直连优先**策略：只要两端网络（局域网、同城宽带、常见 Cone NAT）允许，就会通过 WebRTC/ICE NAT 穿透建立点对点直连；仅在企业严苛防火墙或对称 NAT 无法打洞时自动切入低延迟中转，并在网络条件恢复后自动探针尝试回切 P2P。

### 4. 如何保障远程桌面与文件传输安全？
信令认证与媒体控制流均启用加密传输，桌面端支持独立安全码校验与**防窥黑屏**功能（远程操作时自动遮蔽被控端物理屏幕，防止旁边人员偷窥）。所有安装包均带有官方代码签名与 SHA-256 校验，详见 [安全说明](security.md)。

### 5. 支持无人值守和远程开机（Wake-on-LAN）吗？
支持。在被控端电脑登录账号并开启开机自启/无人值守后即可随时远程连入；当目标电脑处于同一局域网下的休眠或关机状态时，若主板与网卡支持 WoL 且同网段有在线主机，可通过 GG远程发送 Wake-on-LAN 唤醒包。

### 6. 双显卡 Windows 笔记本连上后黑屏或掉帧怎么办？
请升级至 `v0.4.9` 及以上版本。`v0.4.9` 已为 Windows 端新增多 GPU DXGI 按适配器池化采集与跨卡安全回退机制，同时启用 MediaFoundation DXVA 主控硬件解码，显著降低 CPU 占用并避免跨显卡黑屏。

### 7. 老版本安卓手机（Android 8 / 9 / 10 / 11 / 12）能否正常使用？
可以。请下载 `v0.4.8` 或更新版本的 Android APK，该版本已专门适配 Chrome 79–99 内核的旧版 WebView。

### 8. 会话结束后为什么旧设备不会一直卡在重连？
自 `v0.4.8` 起，已结束会话的信令状态会准确返回终态通知，客户端收到后立即收敛停止重连，避免无效耗电或反复弹窗。

### 9. 以后会支持 iOS / iPadOS 或 Linux 吗？
iOS / iPadOS 版本正在筹备上线 App Store / TestFlight，具体进度请关注官网下载页 [https://yachihu.cn/download](https://yachihu.cn/download)。

### 10. 遇到连接异常或需要技术支持如何联系？
请将问题现象、控制端/被控端系统版本及客户端版本号提交至 [GitHub Issues](https://github.com/miounet11/ggremote-remote-desktop/issues)，或发送邮件至 `support@yachihu.cn`。
