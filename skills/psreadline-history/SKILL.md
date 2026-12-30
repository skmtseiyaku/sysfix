---
name: psreadline-history
description: "辨别清除 PowerShell 历史后旧命令仍能被调出的原因。"
---

# 区分 PowerShell 会话与持久命令历史

> **按主机核对**　`Clear-History` 影响当前会话，PSReadLine 另有持久文件。不同主机可能使用不同文件，其他会话也可能写回记录。

## 处理步骤

1. 在目标终端使用 `Get-PSReadLineOption | Select-Object HistorySavePath,HistorySaveStyle`，不打印命令记录。明确目标是当前会话还是该主机的持久历史。
2. 仅在用户要求清理本人历史时操作。关闭会写入该文件的会话后，从另一环境处理确认过的路径。不要清除系统审计记录。

## 复查

重开相同终端验证。若曾输入密钥或令牌，另行轮换，清历史无法撤销已暴露的凭据。

## 核对资料

- [微软 · Clear-History 的作用范围](<https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/clear-history>)
- [微软 · PSReadLine 历史保存选项](<https://learn.microsoft.com/en-us/powershell/module/psreadline/set-psreadlineoption?view=powershell-5.1>)
