---
name: desktop-hide-build
description: "撤销手动开启的 Windows 桌面版本号显示。"
---

# 隐藏手动开启的 Windows 桌面版本号

> **版本相关**　`PaintDesktopVersion` 设为 `0` 可尝试隐藏该偏好产生的标记，不会处理激活或测试签名提示。

## 处理步骤

1. 先辨认水印文字。读取 `reg query "HKCU\Control Panel\Desktop" /v PaintDesktopVersion` 并记录是否原本没有此值。
2. 若确实由先前手动开启造成，按记录恢复原值或仅撤销这处新增。完成工作后注销并登录。

### 编写脚本时如何限定范围

输入开启前记录并重读 PaintDesktopVersion。若值已恢复则跳过，若已被其他操作改动则先查原因。只在当前值仍对应手动开启操作时还原原 DWORD，原先缺失时仅撤销新增值。把注册表回读和登录后水印是否消失作为两个独立结果。

## 复查

桌面不再显示手动版本号，winver 仍可正常查看版本。其他水印仍在时按其实际来源排查。

## 核对资料

- [NinjaOne · 版本水印的适用限制](<https://www.ninjaone.com/blog/remove-windows-edition-and-build-watermark-in-windows-11/>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)

相关专题　[桌面显示 Windows 版本号](../desktop-show-build/SKILL.md) · [比较桌面水印注册表文件](../compare-watermark-reg/SKILL.md) · [核实桌面水印回退状态](../verify-watermark-rollback/SKILL.md)
