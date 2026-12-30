---
name: psreadline-history
description: "辨别清除 PowerShell 历史后旧命令仍能被调出的原因。"
---

# 区分 PowerShell 会话与持久命令历史

> **按主机核对**　`Clear-History` 影响当前会话，PSReadLine 另有持久文件。不同主机可能使用不同文件，其他会话也可能写回记录。

## 处理步骤

1. 在目标终端使用 `Get-PSReadLineOption | Select-Object HistorySavePath,HistorySaveStyle`，不打印命令记录。明确目标是当前会话还是该主机的持久历史。
2. 仅在用户要求清理本人历史时操作。关闭会写入该文件的会话后，从另一环境处理确认过的路径。不要清除系统审计记录。

### 编写历史处理脚本

从目标主机传入实际的 HistorySavePath 和保存模式。若只处理内存记录，跳过文件步骤。持久历史可能含密钥，预览仅报告目标是否存在、大小以及是否仍有写入。经确认要清空该文件时，关闭写入它的终端，再核对路径和修改时间。需可撤销时先移至受限位置，明确要求彻底清除时说明不可回退。新开同一主机验证，不把命令文本写到日志中。

## 复查

重开相同终端验证。若曾输入密钥或令牌，另行轮换，清历史无法撤销已暴露的凭据。

## 核对资料

- [微软 · Clear-History 的作用范围](<https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/clear-history>)
- [微软 · PSReadLine 历史保存选项](<https://learn.microsoft.com/en-us/powershell/module/psreadline/set-psreadlineoption?view=powershell-5.1>)
