---
name: windows-open-with
description: "查看某个 Windows 扩展名的打开方式候选项。"
---

# 查看某类文件的打开方式候选应用

> **仅作线索**　`Explorer\FileExts` 按用户和后缀保存多种数据。它不能完整列举已安装软件，候选项也未必是当前默认应用。

## 处理步骤

1. 确定一个后缀，如 .txt。只读查看其 OpenWithList、OpenWithProgids 和用户选择，区分候选与使用记录。
2. 只需改默认程序时走系统默认应用界面。要解除应用接管时先查询实际生效的 ProgID，不删除 FileExts 根键。

在受影响的用户下查看 `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts`，仅展开目标扩展名，例如 `.txt`。

## 复查

分别验证双击行为与右键候选菜单，说明两者可能不同。

## 核对资料

- [微软 · 文件类型与注册表](<https://learn.microsoft.com/en-us/windows/desktop/shell/fa-file-types>)
- [微软 · Windows 默认应用](<https://support.microsoft.com/en-us/windows/apps/change-default-apps-in-windows>)
- [微软 · 查询当前有效关联](<https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nf-shobjidl_core-iapplicationassociationregistration-querycurrentdefault>)

相关专题　[判断扩展名关联与最近使用记录](../file-association-triage/SKILL.md) · [诊断 Windows 文件默认关联](../windows-file-defaults/SKILL.md)
