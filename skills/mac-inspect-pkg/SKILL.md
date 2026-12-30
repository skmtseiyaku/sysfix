---
name: mac-inspect-pkg
description: "检查 macOS 安装包的签名、组件、载荷与安装脚本。"
---

# 在 Mac 上检查和展开 PKG 安装包

> **离线检查**　XAR 外层、嵌套组件与压缩格式各异。直接把任意 Payload 输入 cpio 可能失败，解包也不能证明内容安全。

## 处理步骤

1. 在隔离的临时目录中使用普通用户权限。先核对来源并运行 `pkgutil --check-signature "name.pkg"`，不要启动包内脚本。
2. 查阅本机 `man pkgutil`。若支持，使用 `pkgutil --expand-full "name.pkg" "unpacked"`，目标目录应尚不存在。仅看外层时可用 --expand。

## 复查

检查 Distribution、PackageInfo、Scripts 和 Payload 实际层次。遇到未知签名或解包失败，不以管理员身份强行展开。

## 核对资料

- [Xcode 手册镜像 · pkgutil 工具手册镜像](<https://keith.github.io/xcode-man-pages/pkgutil.1.html>)
