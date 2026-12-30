# 排障索引

按症状查找，或直接搜索应用名称和错误代码。每个链接指向一份独立的 `SKILL.md`。表中“注意事项”提示适用条件或最容易误操作的地方。

## 驱动、网络与电源

| 专题 | 注意事项 |
|---|---|
| [安装与修复 SoundWire 音频设备驱动](skills/install-repair-soundwire-audio/SKILL.md) | 按硬件核对 |
| [处理音频设备名称前的数字前缀](skills/audio-endpoint-label/SKILL.md) | 先查端点 |
| [诊断显卡超时与 TDR 恢复](skills/gpu-tdr-diagnostics/SKILL.md) | 仅限诊断 |
| [定位占用名称的隐藏或虚拟网卡](skills/network-adapter-guid/SKILL.md) | 高风险 |
| [区分 Wi-Fi 名称后缀与重复网络配置](skills/wifi-numbered-adapters/SKILL.md) | 高风险 |
| [排查现代待机联网与唤醒重连](skills/modern-standby-network/SKILL.md) | 旧选项已弃用 |
| [显示或检查睡眠后转休眠选项](skills/hibernate-option-show/SKILL.md) | 区分显示与时长 |
| [恢复休眠选项的原始可见性](skills/hibernate-option-restore/SKILL.md) | 按原值回退 |

## 账户、云端与远程连接

| 专题 | 注意事项 |
|---|---|
| [清除 Windows 设备备份](skills/windows-oobe-backups/SKILL.md) | 账户级操作 |
| [清除 Microsoft 账户中备份的 Windows 偏好](skills/windows-cloud-preferences/SKILL.md) | 账户级操作 |
| [选择 OneDrive 按用户或按计算机安装](skills/onedrive-per-machine/SKILL.md) | 用途限定 |
| [查找 OneDrive 网页搜索历史入口](skills/onedrive-search-privacy/SKILL.md) | 入口待核 |
| [移除指定服务器的旧凭据](skills/manage-saved-credentials/SKILL.md) | 单项操作 |
| [移除远程桌面连接中的旧主机](skills/mstsc-recent-hosts/SKILL.md) | 经典客户端 |
| [辨别旧版 Windows 邮件的 OneSync 登录故障](skills/windows-mail-legacy/SKILL.md) | 旧服务已停用 |
| [排查 iLO 远程控制台的 ClickOnce 缓存问题](skills/ilo-clickonce-cache/SKILL.md) | 高风险 |
| [排查 Sony Digital Paper 配对证书](skills/sony-digital-paper-cert/SKILL.md) | 限定机型 |

## 应用、文件关联与系统策略

| 专题 | 注意事项 |
|---|---|
| [诊断 Windows 文件默认关联](skills/windows-file-defaults/SKILL.md) | 需逐机复核 |
| [判断扩展名关联与最近使用记录](skills/file-association-triage/SKILL.md) | 先查来源 |
| [查看某类文件的打开方式候选应用](skills/windows-open-with/SKILL.md) | 仅作线索 |
| [判断长路径限制来自系统还是应用](skills/windows-long-paths/SKILL.md) | 需应用支持 |
| [排查 Windows Update 组织策略锁定](skills/windows-update-source/SKILL.md) | 先查管理来源 |
| [定位并管理当前用户的登录启动项](skills/windows-startup-items/SKILL.md) | 可用 |
| [核对 winver 中的注册用户和组织](skills/winver-owner-fields/SKILL.md) | 仅作线索 |
| [区分 Adobe 最近使用记录与 Illustrator 偏好](skills/adobe-recent-items/SKILL.md) | 先辨认应用 |
| [核实 Beyond Compare 4 的许可状态](skills/bcompare-license/SKILL.md) | 许可核对 |
| [辨认 Beyond Compare 4 的 CacheID 记录](skills/inspect-bcompare-cache/SKILL.md) | 仅作线索 |
| [定位 Dell 显示器软件遗留的桌面菜单](skills/dell-desktop-menu/SKILL.md) | 需确认归属 |

## 搜索与命令历史

| 专题 | 注意事项 |
|---|---|
| [清理资源管理器的搜索建议](skills/clear-explorer-search/SKILL.md) | 版本相关 |
| [管理 PowerRename 查找与替换历史](skills/powerrename-history/SKILL.md) | 版本相关 |
| [区分 PowerShell 会话与持久命令历史](skills/psreadline-history/SKILL.md) | 按主机核对 |
| [清理 Win+R 的运行记录](skills/windows-run-history/SKILL.md) | 版本相关 |

## 资源管理器、图标与窗口

| 专题 | 注意事项 |
|---|---|
| [恢复文档文件夹的图标和本地化名称](skills/documents-folder-icon/SKILL.md) | 注意重定向 |
| [区分桌面图标、缩略图与托盘缓存](skills/explorer-icon-cache/SKILL.md) | 分项排查 |
| [重置文件夹视图与窗口位置记录](skills/explorer-view-reset/SKILL.md) | 先查模板 |
| [找回 Chrome 窗口并保护用户数据](skills/chrome-window-position/SKILL.md) | 高风险 |
| [重置打开和另存为对话框的记忆状态](skills/windows-file-dialog-state/SKILL.md) | 可能跨应用 |
| [恢复任务管理器的布局与选项](skills/task-manager-layout/SKILL.md) | 版本相关 |
| [判断是否需要刷新开始菜单图标](skills/start-menu-icon-timestamps/SKILL.md) | 避免批量更改 |
| [恢复 Windows 自带应用的窗口位置和大小](skills/app-window-placement/SKILL.md) | 版本相关 |

## 任务栏与桌面显示

| 专题 | 注意事项 |
|---|---|
| [排查旧版 Windows 托盘图标缓存](skills/tray-legacy-cache/SKILL.md) | 高风险 |
| [定位当前用户的托盘图标显示偏好](skills/tray-user-icon-settings/SKILL.md) | 按用户核对 |
| [查找任务栏固定的快捷方式](skills/taskbar-pinned-shortcuts/SKILL.md) | 按用户核对 |
| [显示或隐藏 Windows 虚拟触摸板图标](skills/virtual-touchpad-icon/SKILL.md) | 界面优先 |
| [恢复 Windows 聚焦的桌面说明图标](skills/spotlight-restore-icon/SKILL.md) | 版本相关 |
| [只隐藏 Windows 聚焦的桌面说明图标](skills/spotlight-hide-icon/SKILL.md) | 版本相关 |
| [桌面显示 Windows 版本号](skills/desktop-show-build/SKILL.md) | 版本相关 |
| [隐藏手动开启的 Windows 桌面版本号](skills/desktop-hide-build/SKILL.md) | 版本相关 |
| [比较桌面水印注册表文件](skills/compare-watermark-reg/SKILL.md) | 只读比对 |
| [核实桌面水印回退状态](skills/verify-watermark-rollback/SKILL.md) | 回退检查 |

## macOS 偏好、隐私与安装包

| 专题 | 注意事项 |
|---|---|
| [清理 Finder「前往文件夹」输入历史](skills/mac-finder-go-history/SKILL.md) | 版本相关 |
| [重新识别 Mac 外接键盘类型](skills/mac-keyboard-type/SKILL.md) | 核对布局 |
| [让指定 Mac 应用重新请求隐私权限](skills/mac-reset-privacy/SKILL.md) | 单应用授权 |
| [核对 macOS 系统完整性保护与恢复入口](skills/mac-sip-status/SKILL.md) | 旧步骤有限定 |
| [在 Mac 上检查和展开 PKG 安装包](skills/mac-inspect-pkg/SKILL.md) | 离线检查 |

[返回项目首页](README.md)
