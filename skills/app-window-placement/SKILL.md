---
name: app-window-placement
description: "找回 Windows 内置应用的窗口并处理反复出现的位置错误。"
---

# 恢复 Windows 自带应用的窗口位置和大小

> **版本相关**　`ApplicationFrame\Positions` 只可能与部分实现相关。应用能够单独管理视图位置，不能假定所有布局都写在此处。

## 处理步骤

1. 先记录应用名、版本、显示器排列及缩放。用 Win 加方向键贴靠，或 Win+Shift 加左右键将窗口移回。
2. 在可见屏幕调整窗口后正常关闭并重开。仅单个应用异常时先查该应用偏好，不删除整个 Positions。

## 复查

在同一显示布局重开两次，测试断开外接屏。若应用主动恢复自己的布局，转用其设置。

## 核对资料

- [微软 · 窗口贴靠](<https://support.microsoft.com/en-us/windows/experience/snap-your-windows>)
- [微软 · UWP ApplicationView](<https://learn.microsoft.com/en-us/uwp/api/windows.ui.viewmanagement.applicationview>)

相关专题　[重置文件夹视图与窗口位置记录](../explorer-view-reset/SKILL.md) · [找回 Chrome 窗口并保护用户数据](../chrome-window-position/SKILL.md) · [重置打开和另存为对话框的记忆状态](../windows-file-dialog-state/SKILL.md)
