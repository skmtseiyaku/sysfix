---
name: mstsc-recent-hosts
description: "处理经典 Windows 远程桌面客户端 mstsc 的旧主机下拉记录。"
---

# 移除远程桌面连接中的旧主机

> **经典客户端**　`Terminal Server Client\Default` 的近期条目、每台主机的设置、保存的凭据和 `Default.rdp` 分属不同范围。

## 处理步骤

1. 核实客户端和主机名。在当前用户 Terminal Server Client 的 Default 下只读对照 MRU 条目，不公开整个服务器列表。
2. 按微软指引只移除目标记录。若要忘记登录信息，单独核对凭据管理器中的主机条目。保留其他服务器与默认 RDP 文件。

在受影响用户的 `HKCU\Software\Microsoft\Terminal Server Client\Default` 下核实具体 MRU 值。不要删除整个 Servers 子树来处理单条连接记录。

## 复查

重开 mstsc 核对下拉列表，并检查其他主机设置。若使用 Windows App，改从该客户端管理连接。

## 核对资料

- [微软 · 删除远程桌面最近连接条目](<https://learn.microsoft.com/uk-ua/troubleshoot/windows-server/remote/remove-entries-from-remote-desktop-connection-computer>)
- [微软 · Windows 凭据管理器](<https://support.microsoft.com/en-us/windows/security/credential-manager-in-windows>)

相关专题　[移除指定服务器的旧凭据](../manage-saved-credentials/SKILL.md)
