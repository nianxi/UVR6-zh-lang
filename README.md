# UVR6 中文语言包

这是 Ultimate Vocal Remover 6 的简体中文界面语言包。对应 UVR **6.0.2**，覆盖全部 **3089** 条界面字符串。语言代码是 `zh`，设置里显示为 **中文**。

它只做中文翻译，不包含模型，也不修改 UVR 程序本身。

## 下载

[下载中文语言包（UVR6-zh.zip）](https://github.com/nianxi/UVR6-zh-lang/raw/master/UVR6-zh.zip)

点开即可下载。压缩包里是 `uvr6_zh.qm` 和 `qtbase_zh.qm`，解压后按「放到哪里」复制到 UVR。

## 文件

不想下载上面的zip? 语言文件都在 [`translations`](translations) 目录里。两个都要复制到 UVR：

| 文件 | 作用 |
| --- | --- |
| `uvr6_zh.qm` | 中文语言包。UVR 读取这个文件。 |
| `qtbase_zh.qm` | Qt 自带按钮和菜单的中文，例如「确定」「取消」「保存」。没有它时，这些字仍是英文。 |

## 放到哪里

安装目录是 `UVR.exe` 所在的文件夹。把这两个文件复制到它下面的：

```text
<UVR 安装目录>\uvr6\ui\translations\
```

这个文件夹本来就放着其他语言包，比如 `uvr6_es.qm`、`uvr6_fr.qm` 等。将两个中文文件和它们放在一起即可，不要改文件名。

## 怎么启用

1. 打开 UVR。
2. 进入 **设置 → 通用**。
3. 语言选 **中文**。

Windows 系统语言是中文、并且 UVR 的语言设为「系统」时，会自动使用这份语言包。

如果软件开着的时候才把文件复制进去，先切到 English 再切回中文，或直接重启 UVR。

菜单里没有「中文」时，先确认两个 `.qm` 文件的名字和位置与上表一致。UVR 只会列出覆盖了至少 90% 字符串的语言包。

## 许可

`uvr6_zh.qm` 翻译的是 UVR 界面原文。UVR 程序本身使用 [MIT 许可证](https://github.com/Anjok07/ultimatevocalremovergui)。

`qtbase_zh.qm` 来自 Qt 随 PySide6 提供的 `qtbase_zh_CN.qm`，只用于 Qt 自己的按钮和菜单，著作权归 Qt 项目所有。
