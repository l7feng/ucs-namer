# 变更记录

## 0.1.4 — 2026-12-15 数据根迁到 `D:\Apps\ucsnamer\data`

- `config.py::DEFAULT_DATA_DIR` 改为 `D:\Apps\ucsnamer\data`（`UCS_NAMER_DATA_DIR` 仍可覆盖整个数据根，单测隔离继续用该变量）；`settings.json`、`journal/`、`logs/`、`ipc.json`、`cli-session.json` 随新根走。
- 实迁 1 文件 / 0 B（`logs/ucs-namer.log`，空文件），复制后 SHA256 全等；旧 `D:\ucsnamer` 备份后删除。
- 打包说明文案同步改到新根；版本 `VERSION` / `__init__.py` / `pyproject.toml` → 0.1.4，重打包 `ucs-namer-v0.1.4-onefile`。
- 修正：`packaging/version_info.txt` 同步 0.1.4（此前仍是 0.1.3，导致包内 exe 的 FileVersion/ProductVersion 显示 0.1.3），重打包 onefile；`packaging/build.py::check_versions` 增加 version_info.txt 校验，防止再次漏改。

## 0.1.3 — 2026-12-15 运行数据统一到 `D:\Apps\ucsnamer\data`

- `config.py` 新增 `DEFAULT_DATA_DIR = D:\Apps\ucsnamer\data`：`settings.json`、`journal/`、`logs/`、`ipc.json`、`cli-session.json`、`mcp-session.json` 全部落在该目录，不再写 `%APPDATA%\ucs-namer` 与 `%LOCALAPPDATA%\ucs-namer`；开发调试可用 `UCS_NAMER_DATA_DIR` 覆盖整个数据根目录。
- 旧数据已手工迁移：`%LOCALAPPDATA%\ucs-namer\logs\ucs-namer.log`（0 字节）复制到 `D:\Apps\ucsnamer\data\logs\`，`journal\` 目录一并建好；旧目录原本没有 `settings.json`（从未在设置页保存过），因此没有 Key 或偏好需要搬。
- 打包：单文件版 exe 由 `UCS命名翻译器.exe` 改名为 `UCS Namer.exe`（与 Tools/Exe 交付命名一致），`version_info.txt` 的 FileVersion / ProductVersion 同步 0.1.3。
- 测试：`tests/conftest.py` 用 `UCS_NAMER_DATA_DIR` 隔离数据目录，`test_settings_dir_isolated` 改断言 app_dir == local_dir == 隔离目录；全量 107 项通过。

## 0.1.2 — 2026-11-18 新增（三种翻译方式）

- 设置弹窗由「模型设置」改为「翻译设置」，顶部三段卡片选择翻译方式：**API 模型**（OpenAI 兼容接口，术语最灵活，需 Key 与联网）、**本地规则**（只用 UCS 中文词表与文件名英文，纯离线）、**传统 MT**（机器翻译成英文后再按 UCS 归类，免 Key）。切换即改 pill 文案、翻译按钮文案与自检按钮；**非 API 模式下接口/模型/Key 整组隐藏**（不是置灰），「传统 MT」才出现「MT 服务」下拉，「本地规则」只留引擎选择、说明与「自检」。
- 提示文案按引擎分开：API 讲发送范围，本地规则明确「不发出任何请求」，MT 讲「只把文件名送去翻译」。
- 中文关键词改为只取文件名里的中文；文件名没有中文时**用 UCS 中文子类名占位**（如「其它」「通用」），不再把父文件夹的整套素材标题塞进每一条中文名。
- 修掉批量翻译不能重试的问题：上一轮失败的行带着 `error`，下一轮会被引擎整体跳过，于是一路空 CatID。现在每次开跑前先清空启用行的 `error/translated`。
- 新增 `engine.py` 分发层：`current/label/readiness/translate_rows/test`；缺 Key、缺 Argos 模型包都在开跑前拦截并给出可执行提示。
- 新增 `local_rules.py`：零网络归类。证据顺序为「文件名 CatID 前缀锁定 → 文件名英文打分 → 中文词表打分」；英文打分按 cat_id 词 +10、子类词 +5（多词子类须全词命中）、类别词 +4，仅类别词命中时路由到同类 `*Misc`；中文打分按类别 +3、子类 +4、同义词按长度加权，单一 ≤2 字命中扣 3 分，低于阈值不猜。FXName 优先沿用文件名英文（≥2 个有效词），否则用内置 36 条中文描述词表拼接。未命中不静默猜测，置错误让用户手选。真实素材 307 条实测 **303 条自动归类（98.7%）**。
- 新增 `mt_engine.py`：`google`（`translate.googleapis.com` 免密钥）与 `argos`（离线，需自行 `pip install argostranslate` 并装中→英模型）两种后端，带进程内缓存；只翻译文件名（去扩展名与编号），归类以原文中文为准；**文件名无中文时直接走本地规则**，不消耗翻译额度；调用间隔 0.6 秒、429 退避重试 3 次。
- 通用：`ucs.py` 新增公开 `score(category, text)` 供本地与 MT 引擎共用；`config.py` 增加 `engine`、`mt_provider` 两项并做白名单校验；`api.start_translate` 按引擎分派，`test_connection` 走 `engine.test`。
- 测试：`tests/test_engines.py` 19 项，全量 **107 项通过**。已在 WebView2 实机验证：三选一、切本地规则后 303/307、连续跑两轮仍 303、CatID 列与中文名正确、pill 与按钮文案联动、非 API 模式无 API 字段。

## 0.1.1 — 2026-11-17 修复（表头下方白色遮挡条）

- 现象：列表顶部、表头正下方出现一条约 27px 高、两端圆角的白色横条，盖住首行内容；CatID 列同时整列为空。
- 根因：列表空状态的样式写成了裸选择器 `.empty`，而 `renderTable()` 给未分配分类的素材输出 `<span class="catbadge empty">未分配</span>`，两者撞名。徽标因此拿到空状态容器的 `position:absolute; inset:0; display:flex`，塌成与表格同宽的绝对定位盒子；每条空 CatID 素材各贡献一层 `rgba(255,255,255,0.02)` 白底，本次 307 条全部未分配，叠起来就是一层 ≈90% 不透明的白纸，只在表头吸附层没盖住的那一段露出来。
- 修复：`.empty`、`.empty svg`、`.empty h3`、`.empty p`、`.empty[hidden]` 五条规则全部收窄到 `#emptyState`，只作用于列表空状态容器。
- 连带修好两处：CatID 列的「未分配」徽标恢复为 23px 胶囊（此前被拉成全尺寸绝对定位、整列不可见）；元数据查看与前后对比面板里的 `.v.empty` 空值样式不再被误套成绝对定位。
- 已在 150% DPI 的 WebView2 实机复现并验证：307 条素材滚动、吸附表头、空列表空状态均正常。

## 0.1.0 — 2026-11-11

首个可用版本。

- 批量扫描文件/文件夹，支持 WAV/MP3/FLAC/AIF/AIFF/OGG；扫描只读。
- 在线大模型翻译：OpenAI 兼容 `chat/completions`，JSON 模式，缺失条目单条重试；本地 16 类短名单约束 CatID。
- 双名合成：英文 `CatID_FXName_CreatorID_SourceID` 写元数据；中文 `【（分类_子类）关键词】` 作文件名；保留开头编号、清理非法字符、去重关键词。
- WAV 元数据：`bext.description` 与 iXML `SW_*`，外科替换、原子写入、回读校验；未识别 chunk 逐字节保留。
- 执行与撤销：全量预检、改名、逐条失败报告、CSV 清单、批次 journal 与 byte 级撤销。
- pywebview 单页界面：拖放、预览表、行内抽屉编辑、753 项分类选择、设置与连接测试、执行前确认、结果报告。
- 打包：PyInstaller 目录版与单文件版，应用图标与版本信息。

## 0.1.0 — 2026-11-11 就地更新

版本号与交付目录名不变，直接更新 exe；旧目录由构建脚本改名留底。

- 元数据查看：独立弹窗逐条展示 `bext` 标准字段与 iXML 全字段，空值写「无（空）」；可「弹出为独立窗口」常驻副屏，自带翻页与刷新。
- 前后对比：执行前预览「文件现有 → 将写入」七个字段，已有值标「将被覆盖」，并列出本次不会改动的其他已有元数据；执行后从批次日志回看「执行前 → 实际写入」。
- 批量拖入：一次拖入或多个文件夹一次选择，扫描移到后台线程，按文件夹给出新增数量与重复跳过统计。
- 批量修改：新增独立「选中」列，支持统一设字段、查找替换、批量启停与移除、按完整父目录分组套用。
- 保留 / 覆盖策略仍待人类裁决：本次只做显示与提醒，**未改动写入逻辑**；已有元数据被覆盖时原始 chunk 仍写进批次日志，可整批撤销。
- 新增 `src/ucs_namer/metadata.py` 与 10 项测试；全量 60 项通过。

## 0.1.0 — 2026-11-11 就地更新（界面配色）

- 强调色由青绿 `#33d6c5` 换成冷蓝 `#4d9fff`，深色侧 `#18a99c` → `#2f7fd4`；主按钮渐变、选中态、标签、关键词 chip、表头粘性底等 22 处 `rgba` 与十余处硬编码色一并替换，不再有荧光感。
- 背景整体提亮一档、拉开层次：`#080c11` → `#0b1017`，面板 `#101822` → `#131b26`，凹陷区 `#0a1118/#0b1219` → `#0e151e/#0f1720`，表头 `#101a24` → `#182330`；边框与滚动条同步提亮。
- 次级蓝改为紫调 `#8b9cff`，避免与新的强调蓝撞色；成功态绿色压暗到 `#3fc98f`，只用于「通过 / 已完成」。
- 主按钮与次按钮重建层级：`.btn.primary` 为实心蓝渐变，`.btn.accent` 改为半透明蓝底描边，不再两个都像主操作。
- 窗口底色（HTML 加载前那一帧）同步为 `#0b1017`。

## 0.1.0 — 2026-11-11 就地更新（AI 接入）

版本号与交付目录名仍不变，同一次就地更新内追加。

- 能力层抽取：新增 `src/ucs_namer/api.py`（`CoreApi`），45 个纯数据方法从 GUI 桥里平移出来；`gui/bridge.py` 只留窗口相关动作（原生文件对话框、CSV 保存对话框、独立元数据窗口），签名与行为对前端不变。
- 本地 IPC：新增 `ipc.py`，GUI 进程在 `127.0.0.1` 随机端口监听，端口与随机 token 写入 `%LOCALAPPDATA%/ucs-namer/ipc.json`；只接受回环连接，方法白名单，私有方法与窗口方法一律拒绝。
- 单实例：新增 `instance.py`，用命名互斥体实现；重复启动会把已有窗口顶到前台再退出，避免两个进程抢同一个 `ipc.json`。
- 命令行：新增 `cli.py` 与 `ucs-namer-cmd.exe`，子命令 `scan / list / metadata / diff / preview / apply / undo / report / set / replace / enable / remove / folders / clear / categories`；默认转发给运行中的界面，界面没开时降级为独立会话并在 stderr 提示，独立会话用状态文件在多次调用之间保留清单。
- MCP：新增 `mcp_server.py`，零依赖手写 stdio JSON-RPC，13 个工具（`ucs_scan`…`ucs_categories`）；启动命令 `ucs-namer-cmd.exe mcp`。
- 写盘护栏：`apply` 不带 `--confirm`（CLI）或 `confirm=true`（MCP）时只返回预演结果，一个字节都不写；带确认才走预检 → 原子写入 → journal，返回 `journal_id` 供撤销。
- `execute.py` 新增可按批次 id 撤销的 `undo(journal_id)`，已撤销的批次拒绝重复撤销。
- 打包：`build.py` 新增 `--cmd` / `--all`，交付目录增加 `ucs-namer-cmd-v<版本>/`。
- 新增 28 项测试（IPC 19 + MCP 9）；全量 88 项通过。
- 决策记录见 `docs/adr/0004-ai-access-ipc-mcp-cli.md`。

## 0.1.0 — 2026-11-14 就地更新（配色改黑白）

- 整体配色由冷蓝暗色改为黑白灰单色：底层 `#060607`，面板 `#141416` / `#1a1a1d` / `#242427`，边线 `#35353a`，正文 `#f2f2f3`、次要 `#a3a4a8`、弱 `#75767a`。
- 强调色由冷蓝 `#4d9fff` 改为白 `#ededf0`：主按钮改为实心白渐变（`#fafafa`→`#d8d8db`）配深色字 `#0a0b0c`，次强调按钮改为半透明白底描边，界面只剩一个视觉重心。
- 彩色语义全部并入灰阶：成功 `#cfcfd4`、警告 `#adadb3`、错误 `#f5f5f7`；警告类圆点改空心描边，与实心「成功/错误」区分；已完成行的左侧 3px 条压到 `#85858b`，错误行仍为白，保证两者在无彩色时也能分开。
- 表格徽标 / 提示块 / issue / 报告项按「中性 < 警告 < 成功 < 错误」重排透明度梯度，不再出现所有块看起来一样的平板感。
- `index.html` 内 62 个 hex 与 73 个 rgba 全部重映射，校验后无任何残余色相；`gui/__init__.py` 的窗口底色同步为 `#060607`。
- 旧版界面留底在 `index.html.bak-20261114-bw`。
