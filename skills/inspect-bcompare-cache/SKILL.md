---
name: inspect-bcompare-cache
description: "核对 Beyond Compare 4 的 CacheID 与应用配置的关系。"
---

# 辨认 Beyond Compare 4 的 CacheID 记录

> **仅作线索**　CacheID 是需要核实用途的本地值。不要据此推断用户是否获得授权，也不要为找回比较规则而清空缓存。

## 处理步骤

1. 先确定用户遇到的是许可提示还是配置丢失。只读查看版本和报错，不导出整套产品设置到公共日志。
2. 许可问题按厂商流程核实。配置问题优先使用应用自带的设置导出和恢复功能，无需运行任何激活脚本。

## 复查

以注册信息或比较规则恢复为准，不以某个注册表值消失为准。

## 核对资料

- [Scooter Software · Beyond Compare 4 许可条款](<https://www.scootersoftware.com/kb/licensev4>)
- [微软 · reg delete 的作用范围](<https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-delete>)

相关专题　[核实 Beyond Compare 4 的许可状态](../bcompare-license/SKILL.md)
