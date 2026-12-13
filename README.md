# InoTouchPad HMI 工具包

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

在 Windows 上将 JSON 规格或 HTML 原型转换为可在 InoTouchPad 原厂编辑器中打开的触摸屏工程，也可以回读和修改已有工程。工具包既可作为 Codex 技能使用，也可直接从 PowerShell 运行。

**[下载工具包（ZIP）](https://github.com/taozhejun/inotouchpad-hmi/releases/latest/download/inotouchpad-hmi.zip)** · [最新版本说明](https://github.com/taozhejun/inotouchpad-hmi/releases/latest)

## R28.8 许可更新

解压后可在工具包根目录查看 `LICENSE`。本版保留 R28.7 的全部功能。

## R28.7 现场参数与 S7 对账

新增 `tools/field_ops.py`。`protect-params` 可批量设置写入权限，支持 `--dry-run` 预览。`set-limit` 可按变量名或 PLC 地址修改输入上下限并回读校验。`audit-s7-db` 可对照博途 DB XML 和可选的 SCL 文件检查地址、类型与限幅。修改工程时建议用 `-o` 另存副本。

## 支持的工具

工具包提供 **30 个 Python 命令行工具**，位于 `tools/` 目录。

| 用途 | 可以做什么 | 工具（省略 `.py`） |
| --- | --- | --- |
| 现场调试 | 批量设置参数权限、调整输入范围、核对 S7 变量 | field_ops |
| 环境与模板 | 检查本机依赖、核验工程模板、启动原厂编辑器 | `doctor`、`templates`、`launch_editor` |
| 原型与工程生成 | 从 HTML 采集画面，校验 JSON 规格并生成可编辑工程 | `prototype_hmi`、`spec_check`、`generate`、`nl_pipeline` |
| PLC 与多出入口 | 导入 PLC 点表，按出入口和模式展开画面，绑定变量与控件状态图 | `plc_point_table`、`port_matrix`、`port_bindings`、`port_state_artwork`、`spec_finalize`、`port_project` |
| 工程查看与编辑 | 查看画面和变量，导出工程数据，修改控件并回写工程 | `itp_inspect`、`extract`、`export_edit` |
| 校验与交付 | 检查工程结构、规格一致性和编解码往返结果，执行原厂检查与交付验收 | `validate`、`fidelity_test`、`checks_official`、`delivery_rules`、`acceptance`、`delivery` |
| 模拟器与画面对比 | 记录模拟器点击结果，对比画面像素差异 | `sim_click_check`、`r21_pixel_gate` |
| 开发与维护 | 转换工程数据库，解析 Qt 属性和 SimpleCrypt 数据，分析控件属性并同步开发工作区 | `itpcrypt`、`qds_parse`、`simplecrypt_util`、`prop_workbench`、`sync_skill_workspace` |

## 安装与首次自检

1. 下载 ZIP，将其中的 `inotouchpad-hmi` 文件夹解压到可写目录。作为 Codex 技能使用时，解压到 `%USERPROFILE%\.codex\skills\`，然后调用 `$inotouchpad-hmi`。
2. 安装 Python 3，按包内 `INSTALL.md` 配置依赖和原厂软件路径。工程编解码需要原厂安装中的 `sqlite3.dll`，编译和模拟需要原厂编辑器和模拟器。
3. 在解压后的 `inotouchpad-hmi` 目录打开 PowerShell，检查环境和随包示例规格。

```powershell
python -X utf8 tools/doctor.py --require-vendor
python -X utf8 tools/spec_check.py specs/demo.json
```

支持的控件、动作和 PLC 驱动详见包内 `CAPABILITY_MATRIX.md`。

## 许可证

本仓库及发布的工具包中由 taozhejun 持有版权的代码采用 [MIT 许可证](LICENSE)。允许商用、修改和再分发。分发软件副本或实质性部分时，请保留版权声明和许可声明。第三方组件及原厂软件遵循各自的许可条款。
