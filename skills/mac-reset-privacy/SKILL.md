---
name: mac-reset-privacy
description: "让指定 macOS 应用重新请求某项隐私权限。"
---

# 让指定 Mac 应用重新请求隐私权限

> **单应用授权**　重置会移除之前的选择，不会自动授予权限。使用服务名和应用标识限制范围，避免重置所有应用。

## 处理步骤

1. 在“系统设置 → 隐私与安全性”确认目标应用和权限，优先在界面调整。记录原选择并退出目标应用。
2. 确需重现首次弹窗时，核对 `man tccutil`、服务名和应用标识。示例 `tccutil reset Calendar com.example.company` 只表示参数结构，使用真实标识替换示例。

### 编写脚本时如何限定范围

要求输入一个明确的服务名和从目标应用核实的 bundle ID。任一参数缺失或仍为示例时终止，避免退化为全局重置。预览目标组合并记录原授权选择，确认后将二者作为独立参数传给 tccutil。发生错误时保留退出状态，不扩大范围重试。重新触发对应功能，由用户在提示或系统设置中恢复所需选择。

## 复查

重新打开应用并触发对应功能，由用户决定是否允许。若为组织管理配置，联系管理员。

## 核对资料

- [Apple 开发者 · 按服务和应用重置隐私授权](<https://developer.apple.com/documentation/xcode/resetting-access-to-protected-resources-in-macos>)
