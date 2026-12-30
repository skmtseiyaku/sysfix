---
name: tray-legacy-cache
description: "识别旧版 Windows 通知区域缓存损坏与单个应用未运行的区别。"
---

# 排查旧版 Windows 托盘图标缓存

> **高风险**　部分系统使用 `TrayNotify` 下的 `IconStreams` 和 `PastIconsStream`，新版本还可能使用 `NotifyIconSettings`。强制重启可能丢失工作。

## 处理步骤

1. 先确认应用进程是否正在运行，并查看“个性化 → 任务栏”中的托盘设置。单个图标缺失时先重启对应应用。
2. 确认是旧缓存问题后，先记录图标偏好并导出准确的 TrayNotify 键，再评估是否重建缓存。未保存工作时不要强制结束资源管理器或重启。

### 编写托盘缓存排查脚本

按当前用户分别检查旧版缓存值与新版每应用设置是否存在。记录值的类型、长度和目标程序运行状态，不打印二进制内容。若只有新版设置或仅单个程序未运行，跳过旧缓存分支。确认需要重建时先保存原值，限定到已核实的缓存项，遇到占用就停止。重新登录后对照其他图标的偏好，异常时按原类型恢复本次改动。

## 复查

检查应用重新启动后图标与溢出区域。若桌面未恢复，可在任务管理器运行 explorer.exe。

## 核对资料

- [微软 · 自定义任务栏和系统托盘](<https://support.microsoft.com/en-us/windows/experience/personalization/customize-the-taskbar-in-windows>)
- [ElevenForum 社区 · 托盘历史与偏好社区记录](<https://www.elevenforum.com/t/clean-system-tray-icons.42968/>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)

相关专题　[定位当前用户的托盘图标显示偏好](../tray-user-icon-settings/SKILL.md) · [查找任务栏固定的快捷方式](../taskbar-pinned-shortcuts/SKILL.md) · [显示或隐藏 Windows 虚拟触摸板图标](../virtual-touchpad-icon/SKILL.md)
