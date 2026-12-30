---
name: mac-keyboard-type
description: "排查外接 ANSI、ISO、JIS 键盘识别错误或符号输入异常。"
---

# 重新识别 Mac 外接键盘类型

> **核对布局**　部分 macOS 版本的键盘识别记录位于 `/Library/Preferences/com.apple.keyboardtype.plist`。该文件可能影响多把键盘。

## 处理步骤

1. 先确认外接键盘的物理布局、输入法和修饰键。若仅某种输入法异常，先更换输入源测试。
2. 优先使用系统设置中可用的更改键盘类型入口，或重新连接未识别的键盘启动设置助理。避免直接删除系统级偏好。

## 复查

测试左右 Shift 附近键、反斜杠和符号输入，同时确认其他键盘仍正常。

## 核对资料

- [Apple · 指定 Mac 键盘类型](<https://support.apple.com/en-gb/guide/mac-help/mchlp2886/26/mac/26>)
- [Samuelsson · 键盘识别偏好文件的实测记录](<https://samuelsson.dev/enable-keyboard-setup-assistant-if-change-keyboard-type-is-hidden/>)
