---
name: taskbar-pinned-shortcuts
description: "查找 Windows 任务栏固定的传统快捷方式，或迁移固定项。"
---

# 查找任务栏固定的快捷方式

> **按用户核对**　用户目录会变化。复制快捷方式无法完整恢复排列顺序、商店应用标识或组织下发的策略。

## 处理步骤

1. 在受影响账户打开 `%APPDATA%\Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar`。若目录不存在，直接核查任务栏和应用来源。
2. 个人设备优先使用固定或取消固定。受管环境检查任务栏布局策略与应用标识。迁移前截图记录顺序。

## 复查

重新登录，逐项验证启动路径、应用身份与顺序。对自动复现的固定项先查策略。

## 核对资料

- [微软 · 自定义任务栏和系统托盘](<https://support.microsoft.com/en-us/windows/experience/personalization/customize-the-taskbar-in-windows>)
- [微软 · 任务栏固定项策略](<https://learn.microsoft.com/en-us/windows/configuration/taskbar/pinned-apps>)

相关专题　[排查旧版 Windows 托盘图标缓存](../tray-legacy-cache/SKILL.md) · [定位当前用户的托盘图标显示偏好](../tray-user-icon-settings/SKILL.md) · [显示或隐藏 Windows 虚拟触摸板图标](../virtual-touchpad-icon/SKILL.md)
