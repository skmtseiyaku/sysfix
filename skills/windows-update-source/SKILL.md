---
name: windows-update-source
description: "定位 Windows Update 设置灰显、提示由组织管理或策略在重启后重新出现的原因。"
---

# 排查 Windows Update 组织策略锁定

> **先查管理来源**　设置页面的策略标签只能说明策略类型。要确认来源，先检查设备管理关系，再区分程序读取和成功写入。

## 处理步骤

1. 先核实是否有域、MDM 或单位策略。受管设备交管理员。个人设备比对源策略与活动缓存，必要时捕获 Procmon 中成功的 RegSetValue，区分读取与写入。
2. 优先从已确认的写入来源调整配置。个人设备也应先导出准确的键，仅在授权后更改目标值。不要手动删除策略缓存。

### 只读定位

在受影响的电脑上检查源策略。以下输出可能包含组织信息，仅在本地分析。

```powershell
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" /v NoAutoUpdate
reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" /v AUOptions
schtasks.exe /query /tn "\Microsoft\Windows\WindowsUpdate\Refresh Group Policy Cache"
```

- **值重启后再次出现**　用 Process Monitor 的启动日志过滤 WindowsUpdate 策略路径。先确认目标值已出现，再结束采集。关注成功的 `RegSetValue`，单纯查询不足以归因。核对写入程序的签名和控制更新的设置。
- **源值已消失，界面仍锁定**　检查域策略、设备管理和活动缓存。仅在设备由本人管理、已解决源策略且本机确实存在上述任务时，才考虑从任务计划程序运行该任务。启动成功不代表已完成。
- **无法确认管理来源**　停止更改。请求管理员核实策略，不绕过组织限制。

### 编写策略核对脚本

按“首次检查、调整来源后、重启后”保存三次快照。每次以策略路径和值名为键，分别记录是否存在、类型和数据。把“读取被拒绝”单列，不能当成值缺失。对照任务状态和写入事件，报告哪些设置被重新写入。

脚本默认只比对。若已确认是个人设备上的本地残留，另列获准处理的值和原状态，写入前重读核实。来源不清或状态已变化时退出。回退只恢复本次变更的值。再次出现时回查写入来源，避免定时反复删除。

## 复查

重启后再次确认源值是否回写、任务是否完成及设置开关是否恢复。保留时间线，区分已证实的写入和未复测的触发条件。

## 核对资料

- [微软 · Windows Update 策略设置](<https://learn.microsoft.com/en-us/windows/deployment/update/waas-wu-settings>)
- [微软 · Procmon 启动日志采集方法](<https://learn.microsoft.com/en-us/troubleshoot/windows-client/shell-experience/scenario-guide-black-screen-after-sign-in>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)
