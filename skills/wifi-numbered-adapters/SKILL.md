---
name: wifi-numbered-adapters
description: "区分 Wi-Fi 2 等接口别名、重复网络名称与保存的无线配置。"
---

# 区分 Wi-Fi 名称后缀与重复网络配置

> **高风险**　接口别名、SSID 与系统网络配置文件是不同对象。不可通过夺取受保护键的权限或批量删除接口来清理后缀。

## 处理步骤

1. 用 `Get-NetAdapter -IncludeHidden`、`Get-NetConnectionProfile` 和 `netsh wlan show profiles` 分别核对三类名称，确认当前上网和远程管理依赖哪一项。
2. 仅有别名后缀时优先改名。需要忘记无线配置时使用“管理已知网络”。网络重置作为最后手段，先记录静态地址、VPN 和虚拟交换机。

## 复查

确认重新连接、DNS、VPN 与虚拟网络可用。原始名称未改变但联网正常时，不为消除数字破坏现有连接。

## 核对资料

- [微软 · 查询包括隐藏设备在内的网卡](<https://learn.microsoft.com/en-us/powershell/module/netadapter/get-netadapter/>)
- [微软 · Wi-Fi 和网络重置注意事项](<https://support.microsoft.com/en-gb/windows/experience/connectivity-networking/fix-wi-fi-connection-issues-in-windows>)

相关专题　[定位占用名称的隐藏或虚拟网卡](../network-adapter-guid/SKILL.md)
