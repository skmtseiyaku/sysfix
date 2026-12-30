---
name: clear-explorer-search
description: "清理资源管理器搜索框中不需要的历史建议。"
---

# 清理资源管理器的搜索建议

> **版本相关**　部分版本在当前用户的 `Explorer\WordWheelQuery` 中保存搜索记录。地址栏历史、最近文件和云端建议可能来自其他位置。

## 处理步骤

1. 在原来的资源管理器搜索框确认能复现。先检查是否能逐项移除，或使用文件夹选项中提供的历史清理功能，留意其范围。
2. 获准清空全部该类记录时才考虑导出目标键并处理。若键不存在，停止，不要为此创建新键。

可在本机检查 `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\WordWheelQuery` 是否存在。直接导出可能包含私人搜索词，勿公开分享。

### 编写脚本时如何限定范围

以当前用户和目标搜索框为范围，预览时只报告目标键是否存在以及记录数量，不解析或打印搜索词。单项需求转到界面处理。仅在明确清空这一类记录时保存目标键，并把范围限定在 WordWheelQuery。关闭原窗口再验证，其他位置仍有建议时重新判断来源，不扩大清理范围。需要恢复时先检查是否已有新记录。

## 复查

重新打开相同文件夹的搜索框。若建议仍在，核查是否来自索引或云服务，不扩大到其他历史项。

## 核对资料

- [Microsoft Q&A 社区 · WordWheelQuery 社区答复](<https://learn.microsoft.com/en-us/answers/questions/246991/how-to-erase-recently-used-files-in-file-explorer>)
- [微软 · Windows 文件资源管理器](<https://support.microsoft.com/en-us/windows/experience/fileexplorer/file-explorer-in-windows>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)

相关专题　[清理 Win+R 的运行记录](../windows-run-history/SKILL.md)
