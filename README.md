# InoTouchPad HMI 工具包

在 Windows 上将 JSON 规格或 HTML 原型转换为可在 InoTouchPad 原厂编辑器中打开的触摸屏工程，也可以回读和修改已有工程。工具包既可作为 Codex 技能使用，也可直接从 PowerShell 运行。

**[下载工具包（ZIP）](https://github.com/taozhejun/inotouchpad-hmi/releases/latest/download/inotouchpad-hmi.zip)** · [首个公开版本说明](https://github.com/taozhejun/inotouchpad-hmi/releases/latest)

## 工具数量与用途

首个公开版本的 `tools/` 目录包含 **29 个带独立运行入口的 Python 命令行工具**。这个数量只统计文件名不以下划线开头、带主程序入口的 Python 脚本。下表列出常用工具，便于按任务查找。

| 要做什么 | 常用工具 | 用途 |
| --- | --- | --- |
| 检查运行环境 | `doctor.py` | 检查本机依赖、模板和原厂软件路径 |
| 从原型或规格生成工程 | `prototype_hmi.py`、`spec_check.py`、`generate.py` | 导入 HTML 原型，校验 JSON 规格，从规格生成原生工程 |
| 查看和修改已有工程 | `itp_inspect.py`、`export_edit.py` | 查看工程内容，调整控件位置和尺寸，增删画面或报警 |
| 整理 PLC 点表和多出入口画面 | `plc_point_table.py`、`port_matrix.py` | 整理 PLC 点位，按出入口扩展画面配置 |
| 校验工程和交互 | `validate.py`、`acceptance.py`、`sim_click_check.py` | 检查生成结果、运行验收流程，并按步骤验证模拟器中的点击交互 |

## 安装与首次自检

1. 下载 ZIP，将其中的 `inotouchpad-hmi` 文件夹解压到可写目录。作为 Codex 技能使用时，解压到 `%USERPROFILE%\.codex\skills\`，然后调用 `$inotouchpad-hmi`。
2. 安装 Python 3，按包内 `INSTALL.md` 配置依赖和原厂软件路径。工程编解码需要原厂安装中的 `sqlite3.dll`，编译和模拟需要原厂编辑器和模拟器。
3. 在解压后的 `inotouchpad-hmi` 目录打开 PowerShell，检查环境和随包示例规格。

```powershell
python -X utf8 tools/doctor.py --require-vendor
python -X utf8 tools/spec_check.py specs/demo.json
```

支持的控件、动作和 PLC 驱动详见包内 `CAPABILITY_MATRIX.md`。