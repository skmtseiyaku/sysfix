---
name: winver-owner-fields
description: "解释 winver 中的 RegisteredOwner 和 RegisteredOrganization 字段。"
---

# 核对 winver 中的注册用户和组织

> **仅作线索**　这些安装元数据不能证明当前登录身份、实际设备所有权或许可证归属。界面呈现随系统版本变化。

## 处理步骤

1. 运行 winver 并只读核对两个值。注意截图可能包含真实姓名，不在共享记录中直接公开。
2. 部署新设备时从受支持的安装配置设置。现有设备仅在明确授权和记录原数据后更正所需字段，不改账户或激活状态。

需要检查时，在本机核对 `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion` 下对应的两个值。不要公开粘贴值数据。

## 复查

重新打开 winver 和系统信息对照。若目标实际是更改登录显示名，改查账户设置。

## 核对资料

- [微软 · RegisteredOwner 字段](<https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-registeredowner>)
- [微软 · RegisteredOrganization 字段](<https://learn.microsoft.com/en-au/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-registeredorganization>)
