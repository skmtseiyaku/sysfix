---
name: hibernate-option-show
description: "检查高级电源选项中睡眠后转休眠的选项和超时值。"
---

# 显示或检查睡眠后转休眠选项

> **区分显示与时长**　`HIBERNATEIDLE` 的可见性与超时是不同配置。强制覆盖整个 `Attributes` 会影响其他属性位。

## 处理步骤

1. 先执行 `powercfg /a` 检查休眠和待机类型，再用 `powercfg /qh SCHEME_CURRENT SUB_SLEEP` 查 HIBERNATEIDLE 及电池、接电值。
2. 只需调时长时，在支持该选项的活动方案中分别设置。仅为显示菜单时记录原属性，优先使用系统支持的可见性设置。

休眠超时设置的标准 GUID 为 `9d7815a6-7ee4-497e-8888-515a05f02364`。调整显示属性不会同时设置电池与接电的超时分钟数。

### 编写脚本时如何限定范围

用休眠超时设置的 GUID 定位目标，记录可见性属性和当前方案的两种供电超时。若系统不支持休眠，或只需调整时长，跳过显示属性变更。需要显示时仅调整隐藏标志，保留其他属性位。重新打开高级电源选项，确认菜单可见且两个超时均未改变。保存变更前后的属性供回退使用。

## 复查

重新查询同一方案，分别比对超时和菜单可见性。不要将 2 理解为两分钟。

## 核对资料

- [微软 · 睡眠后转休眠超时](<https://learn.microsoft.com/en-us/windows-hardware/customize/power-settings/sleep-settings-hibernate-idle-timeout>)
- [微软 · powercfg 命令行选项](<https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options?view=windows-11>)

相关专题　[恢复休眠选项的原始可见性](../hibernate-option-restore/SKILL.md) · [排查现代待机联网与唤醒重连](../modern-standby-network/SKILL.md)
