---
name: file-association-triage
description: "判断 Windows 文件打开方式异常与最近文档记录之间的关系。"
---

# 判断扩展名关联与最近使用记录

> **先查来源**　默认处理程序、打开方式列表和最近文档是不同对象。不要为清理一个后缀而删除多个配置子树。

## 处理步骤

1. 确认一个扩展名和目标，是改用另一应用、解除接管，还是清理记录。先在“设置 → 应用 → 默认应用”按后缀查询。
2. 需要判断关联来源时，先查有效 ProgID，保留共享定义和受保护的用户选择。

## 复查

使用无敏感内容的同后缀样本复查。不要把历史条目消失当作已解除默认关联。

## 核对资料

- [微软 · Windows 默认应用](<https://support.microsoft.com/en-us/windows/apps/change-default-apps-in-windows>)
- [微软 · 查询当前有效关联](<https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nf-shobjidl_core-iapplicationassociationregistration-querycurrentdefault>)
- [微软 · 文件类型与注册表](<https://learn.microsoft.com/en-us/windows/desktop/shell/fa-file-types>)

相关专题　[查看某类文件的打开方式候选应用](../windows-open-with/SKILL.md) · [诊断 Windows 文件默认关联](../windows-file-defaults/SKILL.md)
