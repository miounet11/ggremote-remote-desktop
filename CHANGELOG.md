# 版本更新日志 / Release Changelog

## [0.4.10] - 2026-12-09（Windows / macOS / Android / iOS）
- **Android `v0.4.10` (`versionCode=4010`) 全镜像上线**：同步 0.4.10 远控流畅度与低延迟协议升级，优化弱网连接恢复与多端兼容稳定性（v2+v3 签名、16 KiB 对齐、R8 加固）。
- **iOS `v0.4.10` (`CFBundleVersion=4010`) 提交审核与 TestFlight 公测**：完成 App Store 合规调整（移除未使用的 `voip` 后台模式与 WOL 组播权限依赖、校验审核演示账号），同步提交 App Store 审核与 TestFlight 外部公测（`https://testflight.apple.com/join/jJmnGWFp`）。
- **Windows 原生 D3D11/DXGI 渲染层**：新增 `win_display_layer` 硬件加速渲染通道，消除二次 CPU JPEG 编解码开销，大幅提升远控帧率与画面流畅度。
- **低延迟二进制输入通道与多镜像下载优化**：优化鼠标键盘端到端响应速度，完善官网四线路镜像并发探测回退与桌面端更新器连接超时控制。

## [0.4.9] - 2026-12-08（Desktop: Windows & macOS）
- **macOS VideoToolbox 超时自愈与 Intel 兼容**：为 H.264 / H.265 异步编码新增 `2s` 超时保护与会话自动重建，降低息屏或显卡切换场景下的卡死风险；补齐 Intel Mac (`x86_64`) 原生渲染层位置查询支持。
- **Windows 多 GPU DXGI 池化采集与 MediaFoundation 硬件解码**：支持多显卡设备按适配器 LUID 池化采集与跨卡安全切换；新增 Windows MediaFoundation H.264（DXVA / 系统内存 NV12）主控硬件解码并在异常时自动平滑回退 OpenH264。
- **高帧率显示与校验同步**：新增零分配 YUV→JPEG 转换与异步最新帧展示通道，将软件展示帧率上限提升至 `30fps`；同步官网目录中的 Android 版本元数据（`v0.4.8` / `4008`）。

## [0.4.8] - 2026-12-08（Windows / macOS / Android）
- **老版本 Android 兼容升级**：全面兼容 Android 8–12（WebView Chrome 79–99），修复 `video/rtx` SDP 协商、WebCodecs 兼容、高分屏布局及安全接口兜底。
- **信令与跨端互通修复**：消除已结束会话导致的无效重连风暴，优化 Windows MediaFoundation 与 macOS VideoToolbox 关键帧及参数集传输稳定性。

## [0.4.7] - 2026-12-08（Windows / macOS / Android）
- **P2P 直连优先优化**：进一步提升 STUN 优先直连成功率，缩短打洞等待时间，支持网络恢复后自动探测回切 P2P，减少不必要的中转切换。

## [0.4.6] - 2026-12-08（macOS / Android）
- **连接稳定性与启动体验优化**：改进断网重连退避策略、设备列表缓存命中率与后台心跳功耗表现。
