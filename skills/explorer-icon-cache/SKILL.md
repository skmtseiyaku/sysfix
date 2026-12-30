---
name: explorer-icon-cache
description: "诊断快捷方式变白、缩略图缺失或系统托盘图标残留。"
---

# 区分桌面图标、缩略图与托盘缓存

> **分项排查**　三者使用不同机制。不要用同时停止桌面进程、改属性和删除多个数据库的批处理一并清理。

## 处理步骤

1. 先区分异常是空白快捷方式、图片预览，还是托盘残留。保存正在复制或重命名的工作，避免强制结束资源管理器。
2. 缩略图异常优先用系统临时文件清理中的缩略图项目。空白快捷方式先查目标，再按微软图标缓存指引。托盘问题单独处理。

### 编写缓存检查脚本

先验证一个受影响的快捷方式能否解析到实际目标和图标资源，目标失效时转去修复快捷方式。只在当前用户的已核实缓存目录列出图标缓存候选，排除缩略图和其他数据库。若决定重建，先保存工作并按适用系统流程释放占用，文件仍锁定就停止。将选中的缓存临时移出，重新登录后检查缓存是否重建及图标是否恢复，保留原文件至验证结束。

## 复查

重开原文件夹检查图标和缩略图是否分别恢复。若仅单个应用异常，检查该应用路径与注册。

## 核对资料

- [微软 · 修复空白快捷方式图标](<https://learn.microsoft.com/en-gb/troubleshoot/windows-client/shell-experience/application-shortcuts-show-blank-icons>)
- [微软 · Windows 临时文件清理](<https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/free-up-drive-space-in-windows>)
- [微软 · 自定义任务栏和系统托盘](<https://support.microsoft.com/en-us/windows/experience/personalization/customize-the-taskbar-in-windows>)

相关专题　[恢复文档文件夹的图标和本地化名称](../documents-folder-icon/SKILL.md) · [判断是否需要刷新开始菜单图标](../start-menu-icon-timestamps/SKILL.md)
