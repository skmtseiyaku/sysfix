---
name: mac-sip-status
description: "核对 Mac 的系统完整性保护状态以及恢复保护时的启动入口。"
---

# 核对 macOS 系统完整性保护与恢复入口

> **旧步骤有限定**　Intel Mac 可用 Command-R 进入恢复环境。Apple 芯片机型关机后长按电源键进入启动选项，再选择“选项”。不要为普通应用权限问题停用 SIP。

## 处理步骤

1. 先执行只读的 `csrutil status`。确认芯片类型、受影响磁盘和实际报错，不把关闭 SIP 当作应用权限修复。
2. 若目标是恢复标准保护，按 Apple 说明进入对应系统的恢复环境，在已获授权后通过终端执行 `csrutil enable`，再正常重启。

## 复查

复查 SIP 状态。遇到自定义安全策略或受管设备，记录实际状态并停止。

## 核对资料

- [Apple · Mac 系统完整性保护](<https://support.apple.com/en-sg/102149>)
- [Apple · 启动 macOS 恢复环境](<https://support.apple.com/en-us/102518>)
