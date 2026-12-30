# Sysfix

55 个中文排障技能，覆盖 Windows 和 macOS。适合按症状查阅，也可把单个技能交给支持 [Agent Skills](https://agentskills.io/specification) 的工具使用。

**[查看完整索引 →](index.md)**

## 从症状开始

| 遇到的问题 | 先查什么 |
|---|---|
| 重装后扬声器和麦克风一起消失 | [分辨 Intel SST 总线 Code 39 与 OED Code 10](skills/install-repair-soundwire-audio/SKILL.md)，找到最早未启动的设备 |
| Windows 初始设置列出多台旧电脑 | [判断是否需要清理还原列表](skills/windows-oobe-backups/SKILL.md)，避免为了跳过一次还原而清空账户设置 |
| 更新选项呈灰色，重启后设置又变了 | [追踪 Windows Update 策略来源](skills/windows-update-source/SKILL.md)，区分策略读取、实际写入和缓存 |
| 外接显示器拔掉后找不到 Chrome 窗口 | [移动窗口并保留用户数据](skills/chrome-window-position/SKILL.md)，避免误删 Local State |
| Mac 应用不再弹出日历权限提示 | [按服务和应用标识重置授权](skills/mac-reset-privacy/SKILL.md)，限定影响范围 |

## 主题

| 主题 | 篇数 | 示例 |
|---|---:|---|
| [驱动、网络与电源](index.md#驱动网络与电源) | 8 | [安装与修复 SoundWire 音频设备驱动](skills/install-repair-soundwire-audio/SKILL.md) · [恢复休眠选项的原始可见性](skills/hibernate-option-restore/SKILL.md) |
| [账户、云端与远程连接](index.md#账户云端与远程连接) | 9 | [清除 Windows 设备备份](skills/windows-oobe-backups/SKILL.md) · [排查 Sony Digital Paper 配对证书](skills/sony-digital-paper-cert/SKILL.md) |
| [应用、文件关联与系统策略](index.md#应用文件关联与系统策略) | 11 | [诊断 Windows 文件默认关联](skills/windows-file-defaults/SKILL.md) · [定位 Dell 显示器软件遗留的桌面菜单](skills/dell-desktop-menu/SKILL.md) |
| [搜索与命令历史](index.md#搜索与命令历史) | 4 | [清理资源管理器的搜索建议](skills/clear-explorer-search/SKILL.md) · [清理 Win+R 的运行记录](skills/windows-run-history/SKILL.md) |
| [资源管理器、图标与窗口](index.md#资源管理器图标与窗口) | 8 | [恢复文档文件夹的图标和本地化名称](skills/documents-folder-icon/SKILL.md) · [恢复 Windows 自带应用的窗口位置和大小](skills/app-window-placement/SKILL.md) |
| [任务栏与桌面显示](index.md#任务栏与桌面显示) | 10 | [排查旧版 Windows 托盘图标缓存](skills/tray-legacy-cache/SKILL.md) · [核实桌面水印回退状态](skills/verify-watermark-rollback/SKILL.md) |
| [macOS 偏好、隐私与安装包](index.md#macos-偏好隐私与安装包) | 5 | [清理 Finder「前往文件夹」输入历史](skills/mac-finder-go-history/SKILL.md) · [在 Mac 上检查和展开 PKG 安装包](skills/mac-inspect-pkg/SKILL.md) |

## 使用方法

**手动查阅**　打开[索引](index.md)，先读专题开头的适用条件。确认系统版本、目标设备和改动范围，再按步骤检查。使用对照项目验证效果，例如既要确认应用能正常打开文件，也要确认其他后缀的默认程序没有变化。

**在 Codex 中使用**　这里按工具无关的集合形式存放技能，根目录的 `skills/` 用于浏览。按需把其中一个完整目录复制到下表的对应位置，保持文件夹名与 `name` 一致。详细加载规则见 [Codex Skills 文档](https://developers.openai.com/codex/skills/)。

| 生效范围 | 示例路径 |
|---|---|
| 当前项目 | `.agents/skills/install-repair-soundwire-audio/SKILL.md` |
| 当前用户 | `~/.agents/skills/install-repair-soundwire-audio/SKILL.md` |

例如，可以在加载后提出以下请求。

> 使用 `$install-repair-soundwire-audio` 帮我查为什么重装后没有声音。先做只读诊断，说明故障在哪一层，暂不卸载驱动。

单篇技能可以独立使用。“相关专题”链接用于跳转到集合中的其他技能，只安装一篇时可通过仓库索引查看其余内容。

**需要编写脚本时**　从对应专题提取输入、筛选条件和复查方法。先输出拟变更清单，区分无需处理、无法判断和可以执行的情况。对需要写入的步骤，记录原状态和恢复办法。涉及设备、账户和文件路径的参数在目标环境中获取。

## 操作边界

- **先检查，再变更。** 阅读文档不会自动执行命令。修改注册表、移除设备、重置权限或清除云端设置之前，确认操作范围、授权和恢复方式。企业管理的配置交由管理员处理。
- **辨别版本差异。** 系统界面、策略与缓存位置会变化。文中标明旧机制或社区经验的步骤需要在目标版本复核。不要直接导入其他电脑的配置。
- **分享最少的信息。** 提交问题时，附上系统大版本、错误代码、复现步骤、已尝试的方法和期望结果。遮盖账户名、设备实例 ID、网络名称、令牌和绝对路径。不要粘贴完整的注册表导出或原始诊断日志。

## 维护约定

每个技能使用 `skills/<name>/SKILL.md`。文件以 YAML 元数据开头，`name` 与目录名相同，`description` 说明适用场景。正文写清判断条件、操作范围、复查方法和可核实的资料来源。新增或改名时，同步更新索引、主题篇数和相关链接。
