---
name: verify-watermark-rollback
description: "核实关闭桌面版本显示的 REG 是否准确撤销了之前的变更。"
---

# 核实桌面水印回退状态

> **回退检查**　将值设为 0 和移除原本不存在的值是两种状态。仅看桌面效果无法确认配置是否恢复。

## 处理步骤

1. 查阅变更前记录，确认 `HKCU\Control Panel\Desktop` 的 `PaintDesktopVersion` 原本存在、缺失，还是未曾记录。
2. 用 `reg query "HKCU\Control Panel\Desktop" /v PaintDesktopVersion` 查询当前状态。注意区分找不到值和访问被拒绝。

### 编写只读核对脚本

用只读函数返回存在性、类型、数据和读取错误。将当前结果与开启前记录比较，输出已还原、仍有差异或无法判定。用原先缺失、原值为零、拒绝访问三个情形检查判断逻辑。未记录基线时只报告现状，不能因桌面不再显示版本就断言原状态已恢复。

## 复查

分别报告可见效果与当前值是否还原。缺少变更前记录时只报告现状，不推断当初的值。

## 核对资料

- [NinjaOne · 版本水印的适用限制](<https://www.ninjaone.com/blog/remove-windows-edition-and-build-watermark-in-windows-11/>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)

相关专题　[桌面显示 Windows 版本号](../desktop-show-build/SKILL.md) · [隐藏手动开启的 Windows 桌面版本号](../desktop-hide-build/SKILL.md) · [比较桌面水印注册表文件](../compare-watermark-reg/SKILL.md)
