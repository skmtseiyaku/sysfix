---
name: mac-finder-go-history
description: "管理 macOS Finder 前往文件夹输入框中的旧路径。"
---

# 清理 Finder「前往文件夹」输入历史

> **版本相关**　`GoToField` 与 `GoToFieldHistory` 来自特定版本的 Finder 偏好实现。直接改写文件可能被缓存覆盖。

## 处理步骤

1. 在 Finder 用 ⇧⌘G 检查目标建议。只读检查当前用户的 com.apple.finder 偏好是否仍含这两个字段，避免公开历史路径。
2. 优先用界面提供的移除功能。若确需变更偏好，先备份并结束文件复制，限定两个字段。缺键或格式不符时停下。

## 复查

重开 Finder 对照输入框与历史列表。保留侧边栏、最近项目和其他 Finder 偏好。

## 核对资料

- [Apple · 前往指定文件夹](<https://support.apple.com/guide/mac-help/go-directly-to-a-specific-folder-on-mac-mchlp1236/mac>)
- [少数派 · Finder 前往记录的历史实现](<https://sspai.com/post/57560>)
