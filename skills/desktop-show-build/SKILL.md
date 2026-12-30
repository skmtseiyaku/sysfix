---
name: desktop-show-build
description: "排查 Windows 桌面不显示系统版本号的问题。"
---

# 桌面显示 Windows 版本号

> **版本相关**　`PaintDesktopVersion` 是当前用户的桌面偏好，效果随构建变化。它不能改变系统激活状态。需要常驻显示时，值 `1` 是可测试的设置。

## 处理步骤

1. 只需核对版本时先运行 `winver`。需要常驻显示时，查询 `reg query "HKCU\Control Panel\Desktop" /v PaintDesktopVersion`，记录原值或缺失状态。
2. 仅在用户确认后将原有 DWORD 设为 1，原先没有时仅新建该值，注销再登录。若没有显示，改用系统信息或桌面信息工具，不叠加其他水印修改。

### 编写脚本时如何限定范围

查询当前用户的 PaintDesktopVersion，把值不存在、DWORD 0、DWORD 1 和读取失败分开。只对前两种情况生成设置为 1 的计划，记录原值是否存在和原类型。其他类型不自动转换。执行后先回读，再由用户正常注销并登录确认显示。回退时仅撤销本次写入。

## 复查

核对显示的内部版本与 winver 一致。回退到原值，原先无此值时移除新增值。

## 核对资料

- [NinjaOne · 版本水印的适用限制](<https://www.ninjaone.com/blog/remove-windows-edition-and-build-watermark-in-windows-11/>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)

相关专题　[隐藏手动开启的 Windows 桌面版本号](../desktop-hide-build/SKILL.md) · [比较桌面水印注册表文件](../compare-watermark-reg/SKILL.md) · [核实桌面水印回退状态](../verify-watermark-rollback/SKILL.md)
