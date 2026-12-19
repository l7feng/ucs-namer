# AGENTS.md — UCS Namer 协作与发版约定

本文件给后续接手的人/Agent 使用，只写现状与硬约束；面向使用者的口径见 [`README.md`](README.md)。

中文音效文件名 → UCS 8.2.1 元数据与中文 UCS 文件名的批量翻译与改名工具：pywebview 单页界面 + Python 后端，可执行改名并把 `bext` / iXML 写进 WAV，支持按批次撤销，另带 CLI 与 MCP 入口。当前版本 `0.1.4`（`VERSION`）。

## 目录职责

- `src/ucs_namer/`：主包。`engine.py` / `mt_engine.py` / `local_rules.py` / `llm.py`（三种翻译方式）、`ucs.py` + `ucs_data.py`（UCS 分类常量，后者由 TSV 生成）、`naming.py`（文件名与 UCS 名拼接）、`scan.py`（递归扫描）、`execute.py`（预检与执行）、`metadata.py`（`bext` / iXML 原子写）、`journal.py`（批次日志与撤销）、`api.py`（前端桥）、`ipc.py`（界面进程复用与 token）、`instance.py`（单实例）、`config.py`（数据根与设置）、`cli.py`、`mcp_server.py`；`audio/`、`gui/` 为音频处理与页面资源。
- `tests/`：pytest 用例（`test_engines.py`、`test_execute.py`、`test_gui_features.py`、`test_ipc_cli.py`、`test_llm.py`、`test_mcp_tools.py`、`test_naming.py`、`test_ucs.py`、`test_wav_meta.py`），`conftest.py` 用 `UCS_NAMER_DATA_DIR` 隔离数据目录。
- `packaging/`：`build.py`（打包与交付装配）、`entry.py` / `entry_cmd.py`（两个入口）、`ucs-namer-*.spec`（PyInstaller spec，入仓）、`version_info.txt`（Windows 文件属性版本）。
- `scripts/build_ucs.py`：由 `docs/UCS分类表-8.2.1.tsv` 生成 `src/ucs_namer/ucs_data.py`（TSV 是唯一数据源）。
- `docs/`：`UCS命名规范.md`、`UCS分类表-8.2.1.tsv`、`adr/0001`–`0004`（决策记录，只追加）。
- `STRUCTURE.md`：仓内落点契约；`CHANGELOG.md`：按版本倒序；`Temp/`：一次性产物（忽略，仅 `.gitkeep`）。
- `src/ucs_namer.egg-info/`、`build/`、`dist/`、`.venv/`、`.smoke/`：生成物或本机环境，不进版本库。

## 命名

- 仓名、包名（`ucs` 前缀的 import 名）、PyPI 名均为 `ucs-namer` / `ucs_namer`；产品名 `UCS Namer`。
- 交付产物 `UCS Namer.exe`；命令行/MCP 版 `ucs-namer-cmd.exe`；发布目录 `ucs-namer-v<X.Y.Z>`、`ucs-namer-onefile-v<X.Y.Z>`、`ucs-namer-cmd-v<X.Y.Z>`。
- 主分支 `main`，发版标签 `vX.Y.Z`（现有标签 `v0.1.1`、`v0.1.2`）。
- 版本号只写在 `VERSION`，由 `packaging/build.py::check_versions` 校验其余三处。

## 分支与提交信息

- trunk-based：改动直接提交到 `main`；一次提交只含一个完整目的，可单独回滚。
- 提交信息 `<type>: <主题>` 或 `<版本号>: <主题>`，主题用中文。
- 远端为 `origin` → `https://github.com/l7feng/ucs-namer.git`。**未获用户授权不 push、不改写历史、不 force push**。

## 开发与运行

- 环境：Python 3.12（本机 `.venv`），`pip install -e ".[dev]"`（dev 含 pytest / ruff / pyinstaller / pillow）；运行期依赖 `pywebview>=5.0` 与系统 WebView2。
- 开发启动：`.venv\Scripts\ucs-namer`（等价 `python -m ucs_namer.gui`）；CLI `.venv\Scripts\ucs-namer-cli`；MCP `.venv\Scripts\ucs-namer-mcp`。
- 界面开着时 `ucs-namer-cmd.exe` 会连到同一进程、共享清单；界面没开时降级为独立会话并在 stderr 提示。
- 写盘护栏：`apply` / `ucs_apply` 默认只预演，必须显式 `--confirm` 或 `confirm=true` 才动文件；每批写 journal，可按批字节级撤销。
- 非 WAV 只改名不写元数据；`RF64` 拒绝写元数据（改名仍可执行并提示）。
- 隐私边界：API Key 只存运行数据目录的 `settings.json`；本地规则零网络；传统 MT 只发文件名；API 模型只发文件名、父目录名、Creator/Source 与候选分类。
- 同机协作：不自动开界面窗口、不抢前台与键鼠、不结束用户正在运行的实例；必须目视确认的界面项写进回报待办。

## 构建与打包

- Python 包栈用 PyInstaller：`.venv\Scripts\python packaging\build.py --onedir`、`--onefile`、`--cmd`、`--all`，产物在 `dist\`；`--out` 指定交付根（默认 `dist\release`）。
- 就地更新交付目录：`.venv\Scripts\python packaging\build.py --all --inplace --out "D:/Apps/ucsnamer/app"`（旧版自动改名留底）。
- 构建前 `check_versions()` 会校验 `VERSION` 与 `src/ucs_namer/__init__.py`、`pyproject.toml`、`packaging/version_info.txt` 一致，不一致直接失败。
- 交付位置 `D:\Apps\ucsnamer\app\`：当前只有 `UCS Namer.exe`、`README.md`、`SHA256SUMS.txt`；命令行/MCP 版 `ucs-namer-cmd.exe` 需单独 `--cmd` 构建。
- `packaging/ucs-namer-*.spec` 入仓，是打包形状的唯一声明，改打包参数改 spec 或 `build.py`，不手工跑 PyInstaller 命令行。

## 版本与发版

- SemVer（`MAJOR.MINOR.PATCH`）：日常开发不动版本号，更新交付版才发版；新功能升 MINOR，纯修复升 PATCH。
- 版本同步点（四处）：`VERSION`、`src/ucs_namer/__init__.py` 的 `__version__`、`pyproject.toml`、`packaging/version_info.txt`；并同步 `CHANGELOG.md`、`README.md` 的版本描述。
- `CHANGELOG.md` 顶部为 `## X.Y.Z — YYYY-MM-DD` 小节，按版本倒序。
- 发布顺序：`.venv\Scripts\python -m pytest` → `ruff check` → `packaging/build.py --all --inplace --out "D:/Apps/ucsnamer/app"` → 校验 exe 的 FileVersion/ProductVersion 与 SHA256 → 重算 `SHA256SUMS.txt` → 回报。
- 覆盖失败或 exe 被占用时中止并如实回报，不结束用户进程。

## 运行数据落点

- 数据根固定 `D:\Apps\ucsnamer\data\`（`src/ucs_namer/config.py::DEFAULT_DATA_DIR`，`UCS_NAMER_DATA_DIR` 可覆盖整个数据根）：`settings.json`、`journal\`（批次日志）、`logs\`、`ipc.json`、`cli-session.json`、`mcp-session.json`。
- IPC 只监听本机回环，token 落在 `ipc.json`，信任边界等同本机用户。
- 源码仓内不落运行数据；测试用 `UCS_NAMER_DATA_DIR` 指向隔离目录。
- 改名的对象是用户素材：改名与元数据写入前必须全量预检（重名、路径过长、不可写），失败保留原文件。

## 禁止进仓与禁止改动

- 禁止进仓（`.gitignore` 已覆盖）：`.venv/`、`__pycache__/`、`*.py[cod]`、`.pytest_cache/`、`.ruff_cache/`、`build/`、`dist/`、`*.spec.bak`、`warn-*.txt`、`.smoke/`、`*.log`、`*.bak-*`、`node_modules/`、`*.bak`、`Temp/*`。
- 不手改：`src/ucs_namer/ucs_data.py`（由 `scripts/build_ucs.py` 从 TSV 生成）、`build/`、`dist/`。
- `packaging/ucs-namer-*.spec`、`STRUCTURE.md`、`docs/adr/` 属契约文件，改动要单独提交并说明原因。
- 判据：一条路径能否进仓，看它能否由仓库内容确定性重建。

## 常用命令

- 测试：`.venv\Scripts\python -m pytest`；当前基线 107 项全通过。本机 `.venv` 未安装包本体时，用 `$env:PYTHONPATH="src"` 后再跑 pytest 同样全过（`pyproject.toml` 已设 `pythonpath`/`testpaths`）。
- Lint：`.venv\Scripts\ruff check .`。
- 生成 UCS 常量：`.venv\Scripts\python scripts\build_ucs.py`（源为 `docs\UCS分类表-8.2.1.tsv`）。
- 打包：`.venv\Scripts\python packaging\build.py --onedir|--onefile|--cmd|--all`；就地更新交付目录：加 `--inplace --out "D:/Apps/ucsnamer/app"`。
- 收尾：清掉 `Temp\`、`.smoke\`、`warn-*.txt` 与一次性日志，仓库内不留构建产物。
