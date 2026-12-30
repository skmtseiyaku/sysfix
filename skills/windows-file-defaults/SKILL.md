---
name: windows-file-defaults
description: "查询扩展名的有效默认程序、用户选择及整机映射。"
---

# 诊断 Windows 文件默认关联

> **需逐机复核**　先确认目标是解除特定应用接管、恢复系统功能，还是让文件保持无默认应用。

## 处理步骤

1. 询问目标后缀与期望的双击行为。先查询单个后缀，再决定是否需要改动。
2. 优先使用默认应用界面或厂商取消关联功能。保护 UserChoice 和共享 ProgID，不为清除一个后缀而重置全部默认应用。

### 用 PowerShell 只读比对

仅在本机检查一个扩展名。下面的代码查询注册表和系统接口，不设置默认应用。输出可能包含程序路径，分享时只提供必要的结论。

```powershell
$ext = (Read-Host 'Extension including the dot').Trim()
if ($ext -notmatch '^\.[A-Za-z0-9_+-]+$') { throw 'Enter one simple extension, e.g. .abc' }

if (-not ('FileAssocProbe' -as [type])) {
    Add-Type -TypeDefinition @'
using System;
using System.Runtime.InteropServices;
public static class FileAssocProbe {
    [ComImport, Guid("4e530b0a-e611-4c77-a3ac-9031d022281b"),
     InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
    interface IRegistration {
        [PreserveSig] int QueryCurrentDefault(
            [MarshalAs(UnmanagedType.LPWStr)] string ext, int type, int level,
            [MarshalAs(UnmanagedType.LPWStr)] out string progId);
    }
    public static string Query(string ext, int level) {
        var cls = Type.GetTypeFromCLSID(new Guid("591209c7-767b-42b2-9fba-44ee4615f2c7"));
        var obj = (IRegistration)Activator.CreateInstance(cls);
        try {
            string id;
            int hr = obj.QueryCurrentDefault(ext, 0, level, out id);
            return hr == 0 ? id : "0x" + hr.ToString("X8");
        } finally { Marshal.ReleaseComObject(obj); }
    }
    [DllImport("shell32.dll")]
    public static extern void SHChangeNotify(int eventId, uint flags, IntPtr a, IntPtr b);
}
'@
}

[pscustomobject]@{
    Extension = $ext
    Effective = [FileAssocProbe]::Query($ext, 1)
    User      = [FileAssocProbe]::Query($ext, 2)
    Machine   = [FileAssocProbe]::Query($ext, 0)
} | Format-List

$history = "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\$ext"
reg.exe query "HKCU\Software\Classes\$ext" /s
reg.exe query "HKLM\Software\Classes\$ext" /s
reg.exe query "$history" /s
```

先查看 `Effective`。`Machine`、`Effective`、`User` 分别对应 0、1、2。`0x80070483` 表示查询层级没有关联，其他错误码需要单独排查。

- 若目标是恢复系统挂载等功能，确认系统处理程序能正常工作即可，无需清空默认项。
- 若特定应用仍然接管，确认它是否自行注册了文件类型，检查组织策略和应用内的取消关联功能。
- `OpenWithList` 和 `OpenWithProgids` 可影响候选项。不要因某应用仍在候选列表中就删除整个扩展名键。

### 把查询改成对照脚本

把上面的单后缀查询封装为函数，输入一个目标后缀和一个作为对照的后缀，分别保存三个层级的返回值和查询错误。通过系统界面调整后再运行一次，按后缀比较生效的 ProgID，并用无敏感内容的样例文件测试。若对照项也变了，先查共享注册和应用设置，从默认应用界面恢复原选择。脚本不直接写入 UserChoice。

## 复查

在同一用户下重新查询并打开无敏感内容的样本。只有目标确为无关联时，才把无有效关联视为成功。

## 核对资料

- [微软 · Windows 默认应用](<https://support.microsoft.com/en-us/windows/apps/change-default-apps-in-windows>)
- [微软 · 查询当前有效关联](<https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nf-shobjidl_core-iapplicationassociationregistration-querycurrentdefault>)
- [微软 · 关联层级枚举](<https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/ne-shobjidl_core-associationlevel>)
- [微软 · 文件类型与注册表](<https://learn.microsoft.com/en-us/windows/desktop/shell/fa-file-types>)

相关专题　[判断扩展名关联与最近使用记录](../file-association-triage/SKILL.md) · [查看某类文件的打开方式候选应用](../windows-open-with/SKILL.md)
