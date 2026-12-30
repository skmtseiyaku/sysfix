---
name: documents-folder-icon
description: "修复 Windows 文档目录图标或本地化名称异常。"
---

# 恢复文档文件夹的图标和本地化名称

> **注意重定向**　OneDrive 重定向可能改变文档的实际路径。递归修改文件属性或覆盖 `desktop.ini` 会影响无关设置。

## 处理步骤

1. 运行 `[Environment]::GetFolderPath('MyDocuments')` 确认真实路径，先查图标是否只在这一个文件夹异常。备份现有 desktop.ini 和属性。
2. 优先使用文件夹属性中可用的还原默认图标功能。确需修复时仅修正目标目录的对应字段，不递归改属性或覆盖无关设置。

### 编写局部修复脚本

用系统返回的目录定位 `desktop.ini`，遇到路径为空、重定向目标离线或无法读取时停止。记录目录和文件各自的属性、原文件编码及目标节。对照同版本正常配置，仅生成 `[.ShellClassInfo]` 下图标或本地化字段的差异。先在临时文件中核对其余节未变，再按授权替换。失败时还原原文件及两处属性，不向子目录传播。

## 复查

重新打开资源管理器，检查名称、路径、同步和图标。异常时恢复原文件与属性。

## 核对资料

- [微软 · 用 Desktop.ini 自定义文件夹](<https://learn.microsoft.com/en-us/windows/desktop/shell/how-to-customize-folders-with-desktop-ini>)
- [微软 · attrib 参数范围](<https://learn.microsoft.com/en-gb/windows-server/administration/windows-commands/attrib>)
- [微软 · 修复空白快捷方式图标](<https://learn.microsoft.com/en-gb/troubleshoot/windows-client/shell-experience/application-shortcuts-show-blank-icons>)

相关专题　[区分桌面图标、缩略图与托盘缓存](../explorer-icon-cache/SKILL.md) · [判断是否需要刷新开始菜单图标](../start-menu-icon-timestamps/SKILL.md)
