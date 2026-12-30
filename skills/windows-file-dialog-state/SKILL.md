---
name: windows-file-dialog-state
description: "排查通用打开或另存为对话框的尺寸、初始位置和历史异常。"
---

# 重置打开和另存为对话框的记忆状态

> **可能跨应用**　`ComDlg32`、`CIDOpen`、`CIDSave` 可能影响多个应用。某些程序另用自己的文件选择器。

## 处理步骤

1. 在两个应用分别打开“打开”和“另存为”，记录受影响的是初始目录、视图、尺寸还是历史。
2. 先在对话框内调整并正常关闭。单一应用优先用其设置。跨应用异常且获准重置时先分别导出相关键，逐项复查。

### 编写只读核对脚本

让脚本在基线、一次打开、一次另存为后分别记录候选键中发生变化的值名和类型，不收集文件名或历史路径内容。每轮只在一个应用里改变一个属性，再以另一应用对照。若不同程序共用同一记录，先说明影响范围。确认需要重置时只保存和处理已定位的项，复测失败则按原类型还原。

## 复查

复测两种对话框，确认默认目录和其他应用未受额外影响。

## 核对资料

- [微软 · 通用文件对话框的持久状态](<https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nf-shobjidl_core-ifiledialog-clearclientdata>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)

相关专题　[重置文件夹视图与窗口位置记录](../explorer-view-reset/SKILL.md) · [找回 Chrome 窗口并保护用户数据](../chrome-window-position/SKILL.md) · [恢复 Windows 自带应用的窗口位置和大小](../app-window-placement/SKILL.md)
