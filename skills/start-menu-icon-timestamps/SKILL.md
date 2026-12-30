---
name: start-menu-icon-timestamps
description: "评估通过更新时间戳刷新开始菜单图标的方法及风险。"
---

# 判断是否需要刷新开始菜单图标

> **避免批量更改**　CMD 中 `copy /b` 配合特殊连接语法可改变文件时间戳。对整个目录使用可能触发同步、备份或构建任务。

## 处理步骤

1. 先检查空白图标对应的目标程序、快捷方式及图标资源是否仍存在，记录当前工作目录。
2. 优先取消并重新固定单个目标，或修复快捷方式。多处图标空白再按微软指引重建图标缓存，不批量改写目录时间。

### 编写只读核对脚本

将一个明确选定的快捷方式和一个正常样本作为输入，只读比较目标是否存在、图标资源能否访问及修改时间。先修复失效目标，重新固定后复查。若要验证时间戳假设，在独立临时目录用测试副本观察变化，记录原时间与结果，不遍历或改写真实开始菜单。

## 复查

关闭再打开“开始”，核实图标和启动目标。原有时间戳只有在有记录时才可准确还原。

## 核对资料

- [微软 · copy 的时间戳语法](<https://learn.microsoft.com/en-gb/windows-server/administration/windows-commands/copy>)
- [微软 · 修复空白快捷方式图标](<https://learn.microsoft.com/en-gb/troubleshoot/windows-client/shell-experience/application-shortcuts-show-blank-icons>)

相关专题　[恢复文档文件夹的图标和本地化名称](../documents-folder-icon/SKILL.md) · [区分桌面图标、缩略图与托盘缓存](../explorer-icon-cache/SKILL.md)
