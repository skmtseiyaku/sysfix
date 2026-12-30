---
name: hibernate-option-restore
description: "撤销修改休眠超时选项可见性后产生的问题。"
---

# 恢复休眠选项的原始可见性

> **按原值回退**　删除 `Attributes` 只有在该值原本不存在时才可能准确回退。该操作不会恢复电池和接电超时。

## 处理步骤

1. 用 `powercfg /qh SCHEME_CURRENT SUB_SLEEP` 找到休眠超时项的 GUID，在电源设置中根据该 GUID 核对 Attributes 与变更前的记录。
2. 原先有值则还原原类型及数据，原先不存在才移除新增值。没有基线时先查电源方案，避免猜测 1 或 2。

### 编写脚本时如何限定范围

把目标 GUID、原属性状态和上次写入的状态作为输入。当前值已等于原状态时直接结束，与上次写入状态不一致时先核对后续改动。只有匹配时才生成恢复计划，区分还原原值和撤销新增值。执行后重读属性并对照电池、接电超时，确认方案参数未变化。

## 复查

核对高级电源界面与 `powercfg /qh SCHEME_CURRENT SUB_SLEEP`。不重置整套电源计划。

## 核对资料

- [微软 · 睡眠后转休眠超时](<https://learn.microsoft.com/en-us/windows-hardware/customize/power-settings/sleep-settings-hibernate-idle-timeout>)
- [微软 · powercfg 命令行选项](<https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options?view=windows-11>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)

相关专题　[显示或检查睡眠后转休眠选项](../hibernate-option-show/SKILL.md) · [排查现代待机联网与唤醒重连](../modern-standby-network/SKILL.md)
