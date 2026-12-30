---
name: tray-user-icon-settings
description: "检查 Windows 托盘图标隐藏、折叠或针对用户的显示异常。"
---

# 定位当前用户的托盘图标显示偏好

> **按用户核对**　只检查当前用户的 `HKCU\Control Panel\NotifyIconSettings`。不要导入含其他账户 SID 的注册表文件，也不要清除整棵配置。

## 处理步骤

1. 在受影响账户中打开个性化的任务栏设置，核对图标是否仅处在折叠区域。先确认程序运行情况。
2. 优先通过界面调整单个应用。若需调查残留记录，只读核对当前用户对应位置，保留其他图标，不使用其他账户的 SID。

### 编写只读核对脚本

在受影响用户会话内枚举 NotifyIconSettings 下的候选项，结合目标程序和一次界面开关前后的差异确认对应项。仅输出匹配数量和显示状态，避免记录完整路径。若候选不唯一或设置未随开关变化，停止推断。优先用界面调整并复测，按记录恢复原开关，不按固定 SID 拼路径。

## 复查

重启目标应用并重新登录后检查显示。若其他图标偏好发生变化，按记录逐项还原。

## 核对资料

- [微软 · 自定义任务栏和系统托盘](<https://support.microsoft.com/en-us/windows/experience/personalization/customize-the-taskbar-in-windows>)
- [ElevenForum 社区 · 托盘历史与偏好社区记录](<https://www.elevenforum.com/t/clean-system-tray-icons.42968/>)

相关专题　[排查旧版 Windows 托盘图标缓存](../tray-legacy-cache/SKILL.md) · [查找任务栏固定的快捷方式](../taskbar-pinned-shortcuts/SKILL.md) · [显示或隐藏 Windows 虚拟触摸板图标](../virtual-touchpad-icon/SKILL.md)
