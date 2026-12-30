---
name: windows-long-paths
description: "排查 Windows 应用遇到长路径报错或同一路径在别处正常的问题。"
---

# 判断长路径限制来自系统还是应用

> **需应用支持**　经典 Win32 MAX_PATH 是 260 个字符，含结尾空字符。自 Windows 10 1607 起，相关长路径行为还要求应用声明 `longPathAware`。

## 处理步骤

1. 用同一文件在短目录和原目录对照测试，区分整条路径、单段名称和云同步限制。只读查询 `reg query HKLM\SYSTEM\CurrentControlSet\Control\FileSystem /v LongPathsEnabled`。
2. 先核实失败应用是否支持长路径。若受策略管理，从策略来源处理。必要时记录原值再启用并重启相关进程；没有应用支持时优先缩短目录。

确认系统允许长路径和应用支持长路径后，仍需检查单个路径组成部分的长度及目标文件系统限制。

## 复查

用原出错应用实际创建、打开、复制同一测试文件。资源管理器成功不能证明另一应用也支持。

## 核对资料

- [微软 · Win32 路径长度限制](<https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation?tabs=powershell>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)
