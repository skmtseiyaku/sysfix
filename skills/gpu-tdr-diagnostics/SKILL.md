---
name: gpu-tdr-diagnostics
description: "排查显卡黑屏、显示驱动超时和 TDR 恢复事件。"
---

# 诊断显卡超时与 TDR 恢复

> **仅限诊断**　微软将 `TdrLevel`、`TdrDelay` 和 `TdrDdiDelay` 等设置用于驱动开发测试。关闭检测或延长阈值可能掩盖故障。

## 处理步骤

1. 记录黑屏对应时间、驱动版本和触发负载。检查可靠性监视器与事件查看器，区分显示驱动重置、应用崩溃和整机死机。
2. 优先复现最小负载，核对 OEM 驱动更新或近期回退条件，排查散热与非默认频率。不要在日常环境修改 TDR 阈值。

## 复查

用相同负载复测，比较新日志。若已有自定义值，先查其来源和变更记录，不按网上默认值批量覆盖。

## 核对资料

- [微软 · TDR 注册表键的开发用途](<https://learn.microsoft.com/en-us/windows-hardware/drivers/display/tdr-registry-keys>)
