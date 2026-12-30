---
name: manage-saved-credentials
description: "处理修改密码后 Windows 仍向指定服务器提交旧凭据的问题。"
---

# 移除指定服务器的旧凭据

> **单项操作**　删除本机保存的凭据不会更改服务端密码。同一条目可能被多个客户端使用，先确保有可用的重新登录方式。

## 处理步骤

1. 打开“控制面板 → 凭据管理器”，区分 Windows 凭据和 Web 凭据。只核对目标主机、别名和用户名，不显示密码。
2. 确认用户仍能通过其他方式登录后，只移除匹配的一个条目。断开相关会话并重新连接，需要时重新保存。

## 复查

应提示重新认证且目标服务可用。其他共享和远程连接应保持正常。

## 核对资料

- [微软 · Windows 凭据管理器](<https://support.microsoft.com/en-us/windows/security/credential-manager-in-windows>)

相关专题　[移除远程桌面连接中的旧主机](../mstsc-recent-hosts/SKILL.md)
