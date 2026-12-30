---
name: ilo-clickonce-cache
description: "排查 HPE iLO 远程控制台无法通过 ClickOnce 启动的问题。"
---

# 排查 iLO 远程控制台的 ClickOnce 缓存问题

> **高风险**　`%LOCALAPPDATA%\Apps\2.0` 可包含多个 ClickOnce 应用及用户配置。不要为修复一个控制台删除整个目录。

## 处理步骤

1. 先确认 iLO 固件版本、控制台类型和下载文件。浏览器 HTML5 控制台故障不适用这一流程。
2. 如果确认是 ClickOnce 客户端，记录错误并从已安装应用中定位该项，优先单独修复或卸载重装。无法分离目标时停止。

## 复查

重新连接同一管理地址并测试其他 ClickOnce 应用。全目录删除可能丢失本地数据，不作为常规修复。

## 核对资料

- [微软 · ClickOnce 缓存的内容](<https://learn.microsoft.com/en-us/visualstudio/deployment/clickonce-cache-overview?view=visualstudio>)
