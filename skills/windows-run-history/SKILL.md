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

### 编写脚本时如何限定范围

把记录值名和 MRUList 的顺序作为一组读取。按完整命令核对目标，在本地预览匹配数量和待移除的标记。找不到唯一对应关系时停止。关闭运行框，保存原记录和顺序后，仅移除选中的记录及顺序串内对应的字符，保留其他项的相对顺序。若其中一步失败，核对是否有并发写入，再成对恢复。

## 复查

重新打开运行框验证。若仍有建议，先区分路径补全和最近命令，停止扩大删除。

## 核对资料

- [Winhelponline · 运行对话框的历史机制](<https://www.winhelponline.com/blog/run-mru-history-not-saved-windows/>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)

相关专题　[清理资源管理器的搜索建议](../clear-explorer-search/SKILL.md)
