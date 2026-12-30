---
name: onedrive-per-machine
description: "判断 OneDrive 是否需要按计算机安装以及如何区分部署与同步故障。"
---

# 选择 OneDrive 按用户或按计算机安装

> **用途限定**　`OneDriveSetup.exe /allusers` 选择按计算机部署。各用户仍需分别登录和配置同步。

## 处理步骤

1. 先确认是客户端缺失、安装范围不符，还是单一账户同步失败。检查安装位置、现有策略和安装程序签名。
2. 确需全机部署时才使用微软官方安装程序和管理员权限运行 `OneDriveSetup.exe /allusers`。普通同步故障先核对登录、空间与同步状态，再按官方流程重置。

## 复查

分别检查目标用户的安装与账户状态，用无敏感内容的测试文件核对双向同步。

## 核对资料

- [微软 · 按计算机安装 OneDrive](<https://learn.microsoft.com/en-gb/onedrive/per-machine-installation>)
- [微软 · 重置 OneDrive](<https://support.microsoft.com/en-us/onedrive/reset-onedrive>)

相关专题　[查找 OneDrive 网页搜索历史入口](../onedrive-search-privacy/SKILL.md) · [清除 Microsoft 账户中备份的 Windows 偏好](../windows-cloud-preferences/SKILL.md) · [清除 Windows 设备备份](../windows-oobe-backups/SKILL.md)
