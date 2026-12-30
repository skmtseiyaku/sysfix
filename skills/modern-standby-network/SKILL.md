---
name: modern-standby-network
description: "排查现代待机时收不到通知或唤醒后网络不可用的问题。"
---

# 排查现代待机联网与唤醒重连

> **旧选项已弃用**　微软自 Windows 10 2004 起弃用旧的待机联网设置。现代待机通常采用自适应联网策略，改变电源选项可见性不能保证持续联网。

## 处理步骤

1. 运行 `powercfg /a` 区分 S0 低功耗空闲与传统 S3。区分睡眠期间收不到通知和唤醒后无法重连。
2. S0 机器可在管理员终端用 `powercfg /sleepstudy` 生成报告，核对具体会话、接电状态和应用需求。唤醒掉线另查无线驱动及系统日志。

旧的“允许待机期间联网”设置 GUID 是 `f15576e8-98b7-4186-b944-eafa664402d9`。它用于识别旧方案，不能作为判断当前网络行为的唯一依据。

## 复查

使用同一网络和电源条件重复睡眠与唤醒。分别报告待机通知、唤醒联网延迟和耗电。

## 核对资料

- [微软 · 旧待机联网设置的弃用说明](<https://learn.microsoft.com/en-us/windows-hardware/customize/power-settings/no-subgroup-settings-allow-networking-during-standby>)
- [微软 · 现代待机的网络连接](<https://learn.microsoft.com/en-au/windows-hardware/design/device-experiences/modern-standby-network-connectivity>)
- [微软 · powercfg 命令行选项](<https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options?view=windows-11>)

相关专题　[显示或检查睡眠后转休眠选项](../hibernate-option-show/SKILL.md) · [恢复休眠选项的原始可见性](../hibernate-option-restore/SKILL.md)
