---
name: chrome-window-position
description: "找回屏幕外的 Chrome 窗口并保留用户配置。"
---

# 找回 Chrome 窗口并保护用户数据

> **高风险**　删除用户数据目录的 `Local State` 可能影响多个配置文件、登录状态和受保护的本地数据。窗口位置问题不应通过此方式修复。

## 处理步骤

1. 先选中 Chrome 窗口，用 Win 加方向键贴靠，或 Win+Shift 加左右键切换显示器。尝试还原、移动、调整大小后正常退出。
2. 若仍异常，核对显示器排列、缩放和启动参数，再用临时配置文件对照。涉及重置前先保护现有用户数据，阅读 Google 的重置范围。

### 编写窗口定位脚本

列出可见的 Chrome 顶层窗口，按选定的窗口句柄读取还原位置，同时取得各显示器工作区。先统一坐标与缩放，再计算窗口与各工作区的交集，负坐标本身不能说明窗口越界。只在确认窗口完全离屏时预览新的位置。执行前复核窗口归属并保存原矩形，移动后正常退出再打开。若移动错误，用原矩形还原，不修改浏览器配置文件。

## 复查

重新启动并确认原配置、窗口、书签和登录状态仍可用。若已误删，停止进一步覆盖，优先找回同一环境的备份。

## 核对资料

- [微软 · 窗口贴靠](<https://support.microsoft.com/en-us/windows/experience/snap-your-windows>)
- [Google · 恢复 Chrome 设置](<https://support.google.com/chrome/answer/3296214?hl=en-GB>)
- [Chromium 源码 · Windows 本地数据保护的历史实现](<https://chromium.googlesource.com/chromium/src/%2B/112.0.5615.165/components/os_crypt/os_crypt_win.cc>)

相关专题　[重置文件夹视图与窗口位置记录](../explorer-view-reset/SKILL.md) · [重置打开和另存为对话框的记忆状态](../windows-file-dialog-state/SKILL.md) · [恢复 Windows 自带应用的窗口位置和大小](../app-window-placement/SKILL.md)
