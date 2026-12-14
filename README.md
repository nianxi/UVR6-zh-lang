# UVR6 中文语言包

Ultimate Vocal Remover 6 的简体中文界面语言包。对应 UVR **6.0.2**，覆盖全部 **3089** 条界面字符串。语言代码是 `zh`，设置里显示为 **中文**。

这是界面翻译，不包含模型，也不修改 UVR 程序本身。模型名、文件名，以及写入设置文件的选项值仍是英文。

## 文件

语言文件都在 [`translations`](translations) 目录里：

| 文件 | 要不要复制到 UVR | 作用 |
| --- | --- | --- |
| `uvr6_zh.qm` | 要 | 中文语言包。UVR 只读取这个文件。 |
| `qtbase_zh.qm` | 要 | Qt 自带按钮和菜单的中文，例如「确定」「取消」「保存」。没有它时，这些字仍是英文。 |
| `uvr6_zh.ts` | 不要 | 给翻译用的源文件。软件运行时不读它。 |

## 放到哪里

把 **`uvr6_zh.qm`** 和 **`qtbase_zh.qm`** 复制到 UVR 安装目录下的这个文件夹：

```text
<UVR 安装目录>\core\uvr6\ui\translations\
```

例如安装在 `E:\UltimateVocalRemover6` 时，完整路径是：

```text
E:\UltimateVocalRemover6\core\uvr6\ui\translations\
```

这个文件夹里本来就有 `uvr6_es.qm`、`uvr6_fr.qm` 等文件。两个中文文件和它们放在一起，不要新建别的目录，也不要改文件名。

`uvr6_zh.ts` 留在本仓库即可，不必放进 UVR。

## 怎么启用

1. 打开 UVR。
2. 进入 **设置 → 通用**。
3. 语言选 **中文**。

Windows 系统语言是中文、并且 UVR 的语言设为「系统」时，会自动使用这份语言包。

如果软件开着的时候才把文件复制进去，先切到 English 再切回中文，或直接重启 UVR。

菜单里没有「中文」时，先确认两个 `.qm` 文件的名字和位置与上表一致。UVR 只会列出覆盖了至少 90% 字符串的语言包。

## 给翻译者

改 [`translations/uvr6_zh.ts`](translations/uvr6_zh.ts)，然后用 Qt 6 的 `lrelease` 重新生成 `uvr6_zh.qm`：

```text
lrelease translations/uvr6_zh.ts -qm translations/uvr6_zh.qm
```

生成结果应为 `3089 finished and 0 unfinished`。把新的 `uvr6_zh.qm` 再复制到上面的 `translations` 文件夹。

英文原文是翻译的键。占位符（如 `{0}`、`{name}`、`<Track A>`）必须原样保留。UVR、MDX-Net、Demucs、Roformer、Apollo、Matchering 等名称保持英文。自动混搭导出文件名中的 `_(AutoMashup)` 也要保持英文，那是写进文件名的后缀。

## 许可

`uvr6_zh.ts` 与 `uvr6_zh.qm` 翻译的是 UVR 界面原文。UVR 程序本身使用 [MIT 许可证](https://github.com/Anjok07/ultimatevocalremovergui)。

`qtbase_zh.qm` 来自 Qt 随 PySide6 提供的 `qtbase_zh_CN.qm`，只用于 Qt 自己的按钮和菜单，著作权归 Qt 项目所有。
