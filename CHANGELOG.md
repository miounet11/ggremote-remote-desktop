# 版本更新日志 / Release Changelog

## [0.4.16] - 2026-12-10（Windows EV 双签名 / macOS Apple Silicon / Android ARM64 / iOS TestFlight & App Store 审核）
- **实时工作台声音反馈引擎**: 新增零依赖 Web Audio 合成声音反馈引擎（支持「仅提醒 / 提醒与完成 / 全部动态」范围配置、`chime` / `bell` / `pulse` 3 套提示音风格、音量调节与即时试听），本机与远端 AI/IDE 任务状态变化及新消息实时提示。
- **工作台项目分组折叠与系统标签净化**: AI 任务列表支持按项目目录分组、卡片与分组折叠/全部展开持久化、点击复制完整目录，并新增多类 AI 工具图标及更严格的内部系统标签过滤。
- **全平台同步更新**: Windows EV 双签名（`0.4.16`）、macOS 公证版（`0.4.16`）、Android 16 KiB 对齐签名包（`0.4.16`, `versionCode=4016`）全镜像上线；iOS `0.4.16`（build `4016`）已同步提交 TestFlight 与 App Store 审核。

## [0.4.15] - 2026-12-10（Windows EV 双签名 / macOS Apple Silicon / Android ARM64 全镜像同步）
- **Windows & Android `v0.4.15` 全镜像发布**: Windows 端同步升级至 `v0.4.15`（DigiCert EV 双签名），包含私有网络独立入口、设备虚拟 IP 直显、实时工作台多屏拓扑视图、分级临时连接安全密钥与 PC 修饰键防粘滞修复；Android 同步发布 `v0.4.15`（`versionCode 4015`，16 KiB 对齐签名 APK）。
- **私有网络独立入口与一键组网**: 左侧导航栏与设备页新增「私有网络」独立入口，支持设备列表直接展示与复制虚拟内网 IP（`10.88.0.x`），并在私有网络页新增总览指标条与「一键组网当前在线设备」。
- **实时工作台 AI CLI 会话净化与路径识别**: 优化桌面端工作台对 AI CLI 会话内容的内部标记过滤与项目路径提取，提升多设备任务进度预览可读性。

## [0.4.14] - 2026-12-10（macOS Apple Silicon；Windows 保持 v0.4.11 EV 签名版）
- **私有网络与快捷访问中心**: 新增同账号跨端设备虚拟组网（`10.88.0.0/24` 虚拟 IP 与唯一别名自动分配），支持一键查看成员在线状态与快速连接。
- **分级临时连接安全密钥与 CLI 会话管理**: 新增分级临时连接密钥（`仅查看` / `工作区协助` / `完整终端`），默认 2 小时有效（最长 7 天，超过 2 小时需密码二次确认），支持限定设备白名单、活跃 CLI 会话实时查看与一键吊销。
- **MCP 私有网络与远程执行能力**: MCP 适配器新增 `gg_private_networks` 与 `gg_ssh_exec` 工具，支持通过云端短期会话验签查询私有内网设备并执行远程命令。

## [0.4.13] - 2026-12-10（macOS Apple Silicon；Windows 保持 v0.4.11 EV 签名版）
- **PC 端实体键盘输入与修饰键防粘滞修复**: 在每次按键注入前实时对账本地修饰键状态，并在切换输入法、触发本机系统快捷键、功能热键或组合输入时立即释放远端残留修饰键，彻底避免普通打字误触发组合键。
- **快捷键面板「自定义组合」加固**: 修复录制按钮拖出松开卡住状态的问题，禁止纯字母/数字/空格误录为组合键，并为快捷按钮补充防误触失焦与异常安全释放保护。

## [0.4.12] - 2026-12-10（macOS Apple Silicon；Windows 保持 v0.4.11 EV 签名版）
- **实时工作台与多屏拓扑视图**: 新增实时工作台快照上报与拉取能力，支持免视频流查看同账号远端设备的多屏/虚拟屏布局、活跃 IDE 与 AI CLI 任务进度，并在通知中心同步任务状态提醒。
- **静止画面清晰度补锐提速**: 缩短运动停止后的清晰度补锐等待时间与冷却周期，支持零丢包中继场景下更快完成文字回锐，提升滚动与切窗后的阅读清晰度。

## [0.4.11] - 2026-12-10
- **macOS 硬件解码内存泄漏双源根治**: 禁止 macOS Tauri 桌面端在 WKWebView 内启用 WebCodecs `VideoDecoder`（彻底消除 `GG远程 Web Content` 派生 `VTDecoderXPCService` 导致的 `IOSurface` 泄漏）；修复 `MacosDisplayLayer` 双重 `objc_retain`、补充 `@autoreleasepool` 守卫并完善 `gg-rtc` `RtcPeer::close()` 任务终止与有界帧队列，根治 3.56 GB OOM 问题。
- **控制面单连接倒置与卡死根治**: 桌面端唯一 `/ws/presence` 长连接改由 Rust `service_agent` 永久托管并桥接至前端，消除 macOS 托盘/App Nap 挂起 WebView 导致的假离线与「正在连接…」永久卡死；对齐轮询与邀请新鲜度窗口（25s / 75s / 150s），手动重连优先走单 RTT `quick-connect`。
- **稳定性、画质与遥测清噪**: 修复 Windows `tao` 托盘退出阶段销毁竞态；降低直连高码率场景的过量 IDR 触发；对 404 设备缩略图做 5 分钟退避并在离线态静默远端 `network_error` 上报。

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
