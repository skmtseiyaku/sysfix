---
name: network-adapter-guid
description: "处理网卡名称已被占用但网络连接中找不到旧设备的问题。"
---

# 定位占用名称的隐藏或虚拟网卡

> **高风险**　在本机对应接口名称、类型和 GUID。不要套用别处的 GUID 或直接删除 TCP/IP 接口键，否则可能中断远程会话。

## 处理步骤

1. 在本地控制台运行 `Get-NetAdapter -IncludeHidden | Select-Object Name,InterfaceDescription,InterfaceGuid,Status`，对比 Connection 下的 Name。确认是否为虚拟交换机、桥接或活动管理链路。
2. 仅为改名时优先改接口别名。确为残留时先备份地址和路由，用虚拟化软件的网络管理工具或设备管理器移除具体设备。

示例：旧虚拟网卡占用名称时，分别对照 `Name`、`InterfaceDescription` 和 `InterfaceGuid`。仅在本机使用 GUID 匹配，分享时将接口标为“网卡 A”“网卡 B”。

## 复查

检查新旧名称、IP、网关、DNS、虚拟机及远程访问。仅有远程会话且没有恢复通道时停止变更。

## 核对资料

- [微软 · 查询包括隐藏设备在内的网卡](<https://learn.microsoft.com/en-us/powershell/module/netadapter/get-netadapter/>)
- [微软 · Wi-Fi 和网络重置注意事项](<https://support.microsoft.com/en-gb/windows/experience/connectivity-networking/fix-wi-fi-connection-issues-in-windows>)

相关专题　[区分 Wi-Fi 名称后缀与重复网络配置](../wifi-numbered-adapters/SKILL.md)
