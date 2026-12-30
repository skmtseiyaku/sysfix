---
name: explorer-view-reset
description: "恢复 Windows 文件夹视图或排查窗口位置未被记住的问题。"
---

# 重置文件夹视图与窗口位置记录

> **先查模板**　`Bags` 和 `BagMRU` 涉及多个文件夹的布局与排序。不同应用可能另存自己的窗口位置。

## 处理步骤

1. 只需找回屏幕外窗口时，先用窗口贴靠或移动到当前显示器。若仅一个文件夹异常，记录其模板、排序及布局。
2. 需要时用文件夹选项的“查看 → 重置文件夹”，先核对同模板影响。不要为单个程序的位置问题清空所有视图。

### 编写只读核对脚本

选取目标文件夹、同模板对照目录和不同模板对照目录，记录各自的列、排序与分组。脚本可在一次界面调整前后分别读取当前用户的 Bags 与 BagMRU，比较发生变化的位置。不能把记录唯一映射到目标时，只报告差异。按模板重置前说明影响范围，回退时按记录还原受影响的视图。

## 复查

重开目标与一个对照文件夹，检查位置、列宽、分组和排序。需要时恢复对应偏好。

## 核对资料

- [微软 · 窗口贴靠](<https://support.microsoft.com/en-us/windows/experience/snap-your-windows>)
- [微软 · Windows 文件资源管理器](<https://support.microsoft.com/en-us/windows/experience/fileexplorer/file-explorer-in-windows>)
- [ElevenForum 社区 · 文件夹视图社区案例](<https://www.elevenforum.com/t/all-folders-are-not-in-list-view-how-do-i-fix-this.43894/>)

相关专题　[找回 Chrome 窗口并保护用户数据](../chrome-window-position/SKILL.md) · [重置打开和另存为对话框的记忆状态](../windows-file-dialog-state/SKILL.md) · [恢复 Windows 自带应用的窗口位置和大小](../app-window-placement/SKILL.md)
