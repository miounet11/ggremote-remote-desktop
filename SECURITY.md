# Security Policy / 安全政策

## 报告安全漏洞

如果你在 **GG远程 (GGRemote)** 官方客户端、安装程序或官网服务中发现任何安全隐患，请通过邮件联系我们：

- **联系邮箱**：`support@yachihu.cn`
- **官方网站**：[https://yachihu.cn/](https://yachihu.cn/)

请勿在公开 Issue 中直接披露未修复的高危利用细节。我们在收到报告后会尽快核实响应并安排修复与签名更新。

## 安装包完整性校验

请在安装前核对各平台发布包的代码签名与 [CHECKSUMS.txt](CHECKSUMS.txt) 中的 SHA-256 哈希值：

- **Windows**：EV 双签名证书发布者应为 `Kunshan Xingwang Shuke Network Technology Co., Ltd.`，且带有效可信时间戳。
- **macOS**：Apple Developer ID (`2B7JZ4N26U`) 签名并已通过 Apple 官方公证与 Staple。
- **Android**：APK v2+v3 签名证书 SHA-256 指纹为 `91913e69cbb4458e544e20393b23693a1431916e5d0923b610c822897100110b`。
