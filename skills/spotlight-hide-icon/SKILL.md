---
name: spotlight-hide-icon
description: "保留 Windows 聚焦壁纸并隐藏“了解此图片”桌面图标。"
---

# 只隐藏 Windows 聚焦的桌面说明图标

> **版本相关**　这是社区记录的外壳偏好，版本升级后行为可能变化。只改可见性，不删除图标的系统注册。

## 处理步骤

1. 确认要隐藏的图标及当前背景。先查看当前系统的聚焦和桌面设置，记录 NewStartPanel 下原有值。
2. 若界面无单独选项并同意修改，备份后只处理下方列出的单个值。不要删除 CLSID 注册或整个桌面命名空间。

社区方法针对 `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\HideDesktopIcons\NewStartPanel` 下的 `{2cc5ca98-6485-489a-920e-b3e88a6ccce3}`。DWORD 值 1 表示隐藏，撤销时按变更前的状态还原。

### 编写脚本时如何限定范围

以用户范围、NewStartPanel 和下方 CLSID 三者定位唯一值。读出存在性、类型和数据，若已是 DWORD 1 则跳过，类型异常则停止。将原状态和计划写入的 1 成对保存，确认后仅设置这个值。刷新桌面并核对其他图标。还原时依据保存的状态决定恢复数据或撤销新增值。

## 复查

刷新后检查其他图标仍在且聚焦正常。需要还原时恢复旧值，仅在原先缺失时删除新增值。

## 核对资料

- [Winhelponline · 聚焦桌面图标的注册表方法](<https://www.winhelponline.com/blog/remove-learn-about-this-picture-desktop-icon/>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)

相关专题　[恢复 Windows 聚焦的桌面说明图标](../spotlight-restore-icon/SKILL.md)
