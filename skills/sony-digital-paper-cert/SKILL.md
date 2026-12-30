---
name: sony-digital-paper-cert
description: "排查 Sony Digital Paper App 因证书问题无法连接设备。"
---

# 排查 Sony Digital Paper 配对证书

> **限定机型**　`digitalpaper.local` 是厂商文档提到的证书名称，并非足够的身份凭据。根证书影响信任关系，不能仅凭名称决定去留。

## 处理步骤

1. 先核对型号、USB 连接、配对状态和客户端版本。用 certmgr.msc 只读查看当前用户根证书的主题、颁发者、指纹与有效期。
2. 确认与目标设备匹配后，才按适用的厂商流程修复配对。如涉及移除，先备份准确的公有证书并确认恢复来源，保留系统防护。

## 复查

检查能否重新配对和同步。遇到陌生根证书、企业管理或无恢复来源时停止。

## 核对资料

- [Sony · Digital Paper 无法连接](<https://www.sony.com/electronics/support/articles/00183113>)
- [微软 · 证书存储区与查看方法](<https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/inspect-certificates-manage-certificate-stores>)
