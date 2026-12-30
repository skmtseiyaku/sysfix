---
name: compare-watermark-reg
description: "比较两个来源不同的桌面水印 REG 文件是否等效。"
---

# 比较桌面水印注册表文件

> **只读比对**　文件名不同不代表内容不同。先比对字节，再检查两者是否写入同一用户、键、类型和数据。

## 处理步骤

1. 在 PowerShell 中分别对两份文件执行 `Get-FileHash -LiteralPath "示例.reg" -Algorithm SHA256`，将示例路径换成本地待查文件。只在本地比对。
2. 若摘要不同，使用文本编辑器检查节名和所有值。对照 `HKCU\Control Panel\Desktop` 的 `PaintDesktopVersion`，特别检查文件中是否还修改其他键。

### 编写只读核对脚本

只按文本读取两份文件，先识别编码，再按原顺序记录完整键路径、值名、类型、数据及写入或删除动作。摘要不同但看似只差空白时仍需核对重复写入、额外节和删键标记。遇到续行或无法识别的格式，输出待人工复核的行号，不导入文件来试验。

## 复查

报告两份文件是否字节相同、是否都仅操作预期的 DWORD。不双击或导入待查文件。

## 核对资料

- [NinjaOne · 版本水印的适用限制](<https://www.ninjaone.com/blog/remove-windows-edition-and-build-watermark-in-windows-11/>)
- [微软 · 备份和还原注册表](<https://support.microsoft.com/en-gb/windows/experience/backup-recovery/how-to-back-up-and-restore-the-registry-in-windows>)

相关专题　[桌面显示 Windows 版本号](../desktop-show-build/SKILL.md) · [隐藏手动开启的 Windows 桌面版本号](../desktop-hide-build/SKILL.md) · [核实桌面水印回退状态](../verify-watermark-rollback/SKILL.md)
