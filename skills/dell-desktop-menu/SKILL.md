---
name: dell-desktop-menu
description: "处理 Dell 显示器管理工具卸载后仍出现的桌面右键菜单。"
---

# 定位 Dell 显示器软件遗留的桌面菜单

> **需确认归属**　`HKCR\DesktopBackground\Shell\DDM` 属于合并视图。仅凭 DDM 字样无法确认厂商或实际写入位置，需核对命令目标。

## 处理步骤

1. 只读检查 DesktopBackground 下 DDM 的 command、程序路径和签名。在 HKCU 与 HKLM 的 Software\Classes 下分别确认来源。
2. 仍在使用时优先修复对应 Dell 工具。只有目标程序已移除且确认为残留时，才导出实际来源的单个键并处理。

检查 `HKCR\DesktopBackground\Shell\DDM\command` 时只读查看启动目标，不执行未知命令。

## 复查

复查桌面菜单和显示器控制功能。若其他用户也受影响，恢复备份并核对整机范围。

## 核对资料

- [Dell · DDM 右键菜单故障讨论](<https://www.dell.com/community/en/conversations/monitors/ddm-right-click-context-menu-not-working/647f7d26f4ccf8a8deb948b3>)
- [Dell · Dell Display and Peripheral Manager](<https://www.dell.com/support/kbdoc/en-us/000287285/dell-display-and-peripheral-manager-for-windows>)
- [微软 · HKCR 的合并视图](<https://learn.microsoft.com/en-us/windows/win32/sysinfo/merged-view-of-hkey-classes-root>)
