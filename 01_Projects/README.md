# Project Memories

每个项目使用一个稳定 slug，例如：

```text
01_Projects/
├── simple-oscilloscope/
├── cleanscout-rover/
└── carbonrag/
```

## Current Project Entries

| Project | Slug | Path | Notes |
|---|---|---|---|
| [OpenAgents](openagents/README.md) | `openagents` | `F:\Project\OpenAgents` | 本机 Workspace、Codex 领队和 WorkBuddy AI 人工中转 |
| YUSU Codex Knowledge Vault | `yusu-codex-knowledge-vault` | `F:\AcademicHub\0#YUSU` | This vault itself; includes GitHub sync, skill setup, mature ingestion protocol, session inventory, and retrieval decisions |
| Auto Play 宏录制器 | `auto-play` | `F:\Project\auto play` | Windows 游戏宏录制器/连点器；图像识别实验保留为次级路径 |
| 企业微信 DeepSeek Bot | `wecom-deepseek-bot` | `F:\Project\微信智能体\wecom-deepseek-bot` | 企业微信智能机器人长连接后端；Node.js + TypeScript + DeepSeek/Mock Provider |
| Simple Oscilloscope | `simple-oscilloscope` | `F:\Project\Simple Oscilloscope` | STM32F103C8T6 Keil firmware + PySide6/PyQtGraph Windows upper-computer; V0.9.5 hand-in release |
| 2026 电赛 G 题周期信号测量分析装置 | `stm32g474-tjc-display` | `F:\Project\stm32G474VETx\TI`; final code `G_Periodic_Signal_Analyzer\teammate\24` | 比赛已结束，获北京市二等奖；显示与双ADC融合工程 |
| HyperFrames | `hyperframes` | `F:\Project\HyperFrames` | HyperFrames HTML/GSAP video production workspace; first verified 10-second 1920x1080 render |
| CarbonRAG | `carbonrag` | `F:\Project\CarbonRag` | 与“双碳智答”相关；当前只建轻量占位，完整项目史待项目工程师入库 |
| 发票管理归档软件 | `invoice-archive-manager` | `F:\AcademicHub\发票管理归档软件` | Windows 本地发票/合同归档桌面软件；FastAPI + React/Vite + PyWebView |
| CleanScout Rover 总项目 | `cleanscout-rover` | `F:\Project\CleanScout_rover` | 实验室清扫巡检车聚合条目；总项目身份、奖项证据和各工程切片导航 |
| CleanScout_rover 下位机 | `cleanscout-rover-lower-firmware` | `F:\Project\CleanScout_rover` | STM32 lower-firmware slice only: formal OpenRF1 motion controller plus frozen mechanical-arm vendor baseline |
| CleanScout Rover 前后端 | `cleanscout-rover-vue3` | `Git-ys1/CleanScout_rover/vue3`; env root `%CLEANSCOUT_VUE3_ROOT%` / `$CLEANSCOUT_VUE3_ROOT`; HDS evidence `F:\Project\CSc——uniapp\vue3` | CSR/V 线软件交互系统；uni-app frontend + Express backend + edge-relay/OpenClaw/camera workers |
| CleanScout Rover OrangePi AI | `cleanscout-rover-orangepi-ai` | `F:\Project\CleanScout_rover\OrangePi`; board path `~/rk3588_ai` | RK3588 NPU、YOLO11、RealSense 与机械臂视觉链路 |
| 27 考研 - 北交电气学硕 | `kaoyan-bjtu-ee` | `F:\AcademicHub\000资料相关\000考研` | 初试已结束，保留招录资料与备考记录 |
| Video to Codex Spec | `video-to-codex-spec` | `F:\AcademicHub\video-analysis-with-aoai` | 视频场景、关键帧、OCR、ASR 与 `agent_context/` 规格提取工具 |
| YUSU Personal Site | `yusu-personal-site` | `F:\AcademicHub\0#YUSU\07_PersonalSite` | 本地个人展示墙、例程日历、Marginalia 和 YUSU 知识库检索入口；V0.8 local runtime |
| 26 国赛 C 题微网购电调控 | `cumcm2026-c` | `F:\AcademicHub\000资料相关\数模\26国赛` | 北京赛区甲组一等奖。论文、求解工程与 LaTeX 编译经验 |
| [GTBH Game1 独立版](gtbh-game1/README.md) | `gtbh-game1` | `F:\Project\GTBH\GTBH活动相关\my-vue3-project\src\game1-standalone` | 独立 H5 游戏改版与浏览器回归 |
| 北交电气本科毕设 | `bjtu-ee-thesis` | `F:\AcademicHub\000资料相关\00课程\毕业设计` | 2027 届长期重大项目，开题、阅读、仿真、中期、论文与答辩 |

## 新项目入库

1. 从 `05_Templates/project-memory/` 复制一套文件。
2. 用小写短横线命名项目目录，例如 `simple-oscilloscope`。
3. 在项目目录 `README.md` 写明：
   - 项目真实路径
   - 操作系统和主要环境
   - 项目一句话定位
   - 最近一次入库日期
   - 维护该条目的 Codex/用户来源
4. 把旧项目 Codex 提供的经验按文件类型归档。

## 项目目录标准文件

- `README.md`: 项目记忆入口和元信息
- `00_project_brief.md`: 项目定位、目标、阶段
- `01_architecture.md`: 架构、模块、数据流
- `02_runbook.md`: 启动、构建、测试、发布、排障命令
- `03_decisions.md`: 技术决策和原因
- `04_progress.md`: 当前进度和状态
- `05_known_issues.md`: 已知坑点和不要重复犯的错
- `06_todo_next.md`: 下一步任务
- `07_development_history.md`: 成熟项目阶段史
- `08_onboarding_from_zero.md`: 从零接手路线
- `09_session_evidence.md`: 会话、Git 和命令证据索引
- `10_project_summary.md`: 最重要结论和 Memory Routing Audit
- `session-log/`: 大任务原始记录
