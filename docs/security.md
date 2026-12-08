# 安全架构、代码签名与隐私说明

## 1. 传输与会话安全

- **端到端加密**：远程桌面画面、键鼠输入、剪贴板与文件传输会话采用端到端加密保护，防止链路窃听或篡改。
- **被控端隐私保护**：
  - 支持 **防窥黑屏**：远程控制敏感工作界面时可遮蔽被控主机物理显示器。
  - 支持 **安全码 / 独立授权**：未通过安全校验的访问请求会被直接拒绝。
  - 支持 **一键断开**：被控端本地随时拥有最高控制权，可一键终止当前远程会话。

## 2. 官方代码签名与更新校验

所有通过本仓库或官网 `yachihu.cn` 发布的桌面与移动安装包均经过严格签名：

| 平台 | 代码签名主体 | 公证 / 校验方式 |
| :--- | :--- | :--- |
| **Windows** | `Kunshan Xingwang Shuke Network Technology Co., Ltd.` | EV 代码签名（内层主程序 + 外层安装器双签）+ DigiCert 可信时间戳 + OTA Ed25519 签名 |
| **macOS** | `Kunshan Xingwang Shuke Network Technology Co., Ltd.` (`2B7JZ4N26U`) | Apple Developer ID + Hardened Runtime + Apple 官方公证 Staple + OTA Ed25519 签名 |
| **Android** | SHA-256 指纹 `91913e69...7100110b` | APK Signature Scheme v2 + v3 + 16 KiB 对齐 |

你可以在 [CHECKSUMS.txt](../CHECKSUMS.txt) 核对所有最新安装包的 SHA-256 哈希值。

## 3. 隐私政策与账号合规

- 官网隐私政策：[https://yachihu.cn/privacy.html](https://yachihu.cn/privacy.html)
- 官网服务条款：[https://yachihu.cn/terms.html](https://yachihu.cn/terms.html)
- 漏洞反馈与客服联系：`support@yachihu.cn`
