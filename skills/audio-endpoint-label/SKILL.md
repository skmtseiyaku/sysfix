---
name: audio-endpoint-label
description: "处理扬声器或麦克风名称前出现 2- 等数字的情况。"
---

# 处理音频设备名称前的数字前缀

> **先查端点**　编号可能来自重装、重复实例或多组相似设备。若声音正常，优先改端点名称。卸载所有同名设备可能中断音频。

## 处理步骤

1. 在“设置 → 系统 → 声音”中选中实际端点，先测试输出，再查看其属性页是否支持重命名。
2. 若确有重复设备，显示隐藏设备并比较实例 ID、连接状态和驱动。只在确认不再使用且已获授权时移除单个失效实例，保留驱动包。

## 复查

重连设备后确认默认输入和输出都正常。若为 SST 启动失败，转查 SoundWire 专题，避免用改名掩盖故障。

## 核对资料

- [微软 · Windows 声音故障排查](<https://support.microsoft.com/en-us/windows/hardware/audio/fix-sound-or-audio-problems-in-windows>)
- [微软 · PnPUtil 命令语法](<https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax>)

相关专题　[安装与修复 SoundWire 音频设备驱动](../install-repair-soundwire-audio/SKILL.md)
