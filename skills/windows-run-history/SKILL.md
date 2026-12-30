---
name: windows-run-history
description: "移除 Windows 运行对话框中不再需要的条目。"
---

# 清理 Win+R 的运行记录

> **版本相关**　部分版本使用当前用户的 `Explorer\RunMRU` 记录运行历史。清理整键会影响其他命令，路径补全也可能继续出现。

## 处理步骤

1. 按 Win+R 检查目标记录是否在运行框中出现。若只需清除单项，先确认与该命令对应的值和 MRUList，不展示其他私密命令。
2. 优先选择当前界面支持的历史管理方式。确需清空整份历史时先说明范围，导出目标键并保护副本，不处理其他账户。

需要比对时只在本机查看 `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU`，不要在报告中粘贴命令内容。

## 复查

重新打开运行框验证。若仍有建议，先区分路径补全和最近命令，停止扩大删除。

## 核对资料

- [Winhelponline · 运行对话框的历史机制](<https://www.winhelponline.com/blog/run-mru-history-not-saved-windows/>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)

相关专题　[清理资源管理器的搜索建议](../clear-explorer-search/SKILL.md)
