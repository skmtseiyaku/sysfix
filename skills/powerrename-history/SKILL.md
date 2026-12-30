---
name: powerrename-history
description: "管理 PowerToys PowerRename 的查找、替换与上次运行记录。"
---

# 管理 PowerRename 查找与替换历史

> **版本相关**　搜索词、替换词和选择的选项可以分别保存。用空行覆盖 JSON 文件会破坏文件格式。

## 处理步骤

1. 打开 PowerToys → PowerRename，区分历史自动补全与恢复上次选项。关闭不需要的记忆功能，检查现有建议。
2. 若需清除既有记录，先退出 PowerToys、确认实际数据目录并备份，只将命中的 MRU 文件临时移出，保留上次运行配置。

部分版本将查找和替换记录分别保存在 `search-mru.json` 和 `replace-mru.json`。先核实文件名和更新时间，未找到时不要创建空文件。

### 编写可回退的清理脚本

把“查找”“替换”作为独立选项，只将选中类别映射到已确认的文件名。预览文件是否存在及最近修改时间，不输出搜索内容。退出 PowerToys 后将目标文件移到私有临时目录，保留原路径与对应关系，不写入空 JSON。重启后验证另一类历史和选项仍在。若需还原，先退出程序并另存新生成的文件，再将原文件放回。

## 复查

重开 PowerRename 查看两栏建议，无需真的重命名文件。若配置异常，退出后放回原文件。

## 核对资料

- [微软 · PowerRename 选项](<https://learn.microsoft.com/en-us/windows/powertoys/powerrename>)
