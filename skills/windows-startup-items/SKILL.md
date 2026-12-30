---
name: windows-startup-items
description: "追踪 Windows 当前用户登录时自动运行的程序。"
---

# 定位并管理当前用户的登录启动项

> **可用**　`Run` 保存部分启动命令，`StartupApproved` 反映部分启动项的启用状态。启动文件夹、服务和计划任务也可能启动应用。

## 处理步骤

1. 在“设置 → 应用 → 启动”或任务管理器的启动应用页核对名称、发布者与文件路径。
2. 优先切换单个已确认项目的启用状态。若界面找不到，再只读检查 Run 和 `shell:startup`，记录原命令，避免误删安全和管理组件。

当前用户登录启动项可查看 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`。命令行可能含路径或令牌，不要整段发到公开日志。

## 复查

注销再登录，验证目标启动行为。若需回退，在原入口重新启用。

## 核对资料

- [微软 · 配置登录启动应用](<https://support.microsoft.com/en-au/windows/experience/startup-boot/configure-startup-applications-in-windows>)
