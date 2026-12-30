---
name: install-repair-soundwire-audio
description: "安装或排查 Windows SoundWire 音频设备驱动，编写 OOBE 量产驱动安装和修复脚本，区分 Intel SST 总线 Code 39 与 OED 外部库 Code 10。"
---

# 安装与修复 SoundWire 音频设备驱动

> **按硬件核对**　先定位最早无法启动的设备。按目标机型选择签名驱动和生产固件，不沿用其他电脑的 OEM 编号、路径或安装顺序。

## 处理步骤

1. 按总线、OED、SoundWire 控制器、编解码器、音频端点的顺序查找首个未启动的设备。使用下方只读命令核对硬件与错误详情。
2. 只有确认包与硬件、系统版本及固件分支都匹配时，才安装对应的厂商驱动。不要递归安装包含多个硬件分支的整个驱动盘。

### 先定位故障层

以下 PowerShell 命令只读取状态。结果可能含设备实例标识和路径，提交问题时只保留相关的型号、驱动版本和错误代码。

```powershell
Get-PnpDevice -PresentOnly | Where-Object {
    $_.Status -ne 'OK' -or $_.Class -in 'MEDIA','AudioEndpoint' -or
    $_.FriendlyName -match 'Smart Sound|SST|OED|SoundWire|Cirrus'
} | Format-Table Status, Class, FriendlyName -Wrap
pnputil /enum-devices /problem 39 /drivers
pnputil /enum-devices /problem 10 /drivers /properties
```

| 观察 | 下一步 |
|---|---|
| Intel SST BUS 报 Code 39 | 在事件查看器的 `Microsoft-Windows-CodeIntegrity/Operational` 中核对时间、被拦截文件及当前驱动版本。只有日志明确指出撤销时，才按签名撤销处理。选择适配的新版签名驱动，保留签名检查。 |
| BUS 正常，OED 报 Code 10 且显示 `Failed to load external libraries.` | 核对当前绑定的扩展、处理器分支与外部库。文件存在也可能选错了工程版。 |
| 控制器已启动，仍然无声 | 检查编解码器、功放调校、音频端点和应用输出路由。 |

### 检查外部库

```powershell
Get-PnpDevice -PresentOnly | Where-Object Service -eq 'IntcOED' | ForEach-Object {
    $id = $_.InstanceId
    pnputil /enum-devices /instanceid "$id" /drivers
    $key = (Get-PnpDeviceProperty -InstanceId $id -KeyName 'DEVPKEY_Device_Driver').Data
    if ($key) {
        $p = "HKLM:\SYSTEM\CurrentControlSet\Control\Class\$key\Parameters"
        (Get-ItemProperty -LiteralPath $p -ErrorAction SilentlyContinue).OemLibPath
    }
}
```

一个常见误区是只比较版本号。以两套同版本的 Cirrus Dolby/Elliptic 扩展为例，Windows 可能选中了带 `debug_key` 的分支。对照厂商安装脚本、硬件 ID、当前扩展和 `OemLibPath`，先确认目标处理器应使用哪套库。仅见到调试日志通道不能判断驱动类型。

### 选择修复范围

- 若确认工程版误装，按当前设备的已发布名称分别导出原包，校验后先准备好普通版。仅在核对受影响设备、替换来源、回退能力及用户授权后，才考虑卸载已确认的错误扩展。不要套用其他电脑的 `oemNN.inf`。
- 若外部库缺失，使用配套的完整签名包，不手改路径或混拷固件。若厂商同时提供 ES、QS 或多套总线包，独立核实分支和版本。量产分支也可能包含已过时的总线驱动。
- 在全新安装的 OOBE 中，先确认已进入目标 Windows，核对驱动介质盘符和系统架构。按原厂依赖准备扩展、固件和总线，避免使用面向其他型号的安装清单。安装后重新扫描设备，按提示重启。

### 编写 OOBE 安装和修复脚本

将驱动目录、目标平台和执行模式作为输入。默认只生成计划，区分全新安装与在用系统修复。不要在全新安装流程中加入卸载步骤。

1. **建立清单**。按厂商发布包和安装说明，为每个组件记录相对 INF 路径、适用硬件与系统架构、生产分支依据、依赖项及预期设备。只纳入确认过的量产包。检查 INF 引用的库和固件，排除带 `debug_key` 的调试分支。缺依赖、分支不明或同一用途有多个无法区分的候选时，列出冲突并停止。
2. **核对现状**。用上面的查询取得当前设备与驱动匹配关系。将扩展按目标设备和 `ExtensionId` 分组，分别核实候选，不按版本号统一去重。若下游设备尚未枚举，先验证上游，再重新查询。处于目标状态的组件跳过。
3. **按依赖执行**。确认计划后逐包调用 `pnputil /add-driver "<已核对的 INF 路径>" /install`。记录每次退出码和重启要求。失败时暂停依赖该包的步骤，需重启时保存进度，重启后重新检测。包进入驱动存储后仍要核实设备实际绑定和扩展生效情况。
4. **处理已装错的扩展**。若仍命中工程库，单独列出当前发布名、共用该包的设备、替代包和导出位置。先校验导出内容及可恢复的生产包，再按上文条件决定是否移除。无法唯一定位或可能影响其他设备时停止，不循环强制卸载。若替换后设备状态恶化，停止后续安装，按记录恢复已验证可用的签名包。
5. **验收**。重新枚举总线和 OED，对照 `OemLibPath`、问题码及音频端点。用同一清单再次预览，已成功的包不应重复变更。把“待重启”“驱动已启动”和“播放已验证”分开报告。

## 复查

分别报告设备状态、音频端点和实际播放测试结果。征得同意后再测试出声或录音。设备已启动不代表扬声器已出声。

## 核对资料

- [微软 · PnPUtil 命令语法](<https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax>)
- [微软 · 扩展 INF 的选择机制](<https://learn.microsoft.com/windows-hardware/drivers/install/using-an-extension-inf-file>)
- [微软 · Windows 声音故障排查](<https://support.microsoft.com/en-us/windows/hardware/audio/fix-sound-or-audio-problems-in-windows>)

相关专题　[处理音频设备名称前的数字前缀](../audio-endpoint-label/SKILL.md)
