# CleanScout Rover

**当前正式版 C-6.0.8**：已完成网页单目标验收。C-6.1.0 处于试验阶段，整车历史回溯还有 28 项待补。[最新交接](06_todo_next.md)

**C-6.0.5 实车转角与停车过冲**：[最新断点](06_todo_next.md) · [定位和标定结论](10_project_summary.md)。

**C-6.0.3 实车快捷入口已同步**：[指令、静态验证与待复测项](06_todo_next.md)。雷达视野与网页导航仍为调研。

**C-6.0.2 单雷达已恢复**：[A3 供电对照、XSG-0505000HUS 调查与实测复盘](C-6.0.2_A3_power_path.md)。先对照成功条件，再读旧故障记录。

硬件异常或换会话先读 [当前断点](06_todo_next.md) 和 [嵌入式整机排障](../../04_Runbooks/embedded-fault-isolation.md)，再决定是否复测。

## Metadata

- Project Name: CleanScout Rover / 实验室清扫巡检车
- Project Slug: `cleanscout-rover`
- Primary Path: `F:\Project\CleanScout_rover`
- Status: active
- Last Updated: 2027-01-01
- Maintainer/Source: yusu + project-specific Codex sessions

## Role Of This Entry

### C-6.0.0 本地整理与接包门禁

香橙派单机进度见 [[10_project_summary]]、[[06_todo_next]]，静态验收入口为 Raspberrypi/catkin_ws/C-6.0.2.md。

- 主仓 C-6.0.0 已发布，main 和标签发布时同指 b03c721d，前序基线 02a29e57。现役入口为 Raspberrypi、OrangePi、firmware、vue3，跨端说明在 docs，旧工程与本地资料在 archive。未部署到板端或服务器。
- 20261220 交接包留在 archive/local/来件，924 项中按负责人决定合入 238 项，见 archive/local/C6-review/integration.tsv。预设抓取缺少逐步视觉复核；真实抓取效果未验收。
- C-6.0.X 只做 ROS Noetic 主机迁移，否决 ROS2。先备份两板并核对实际版本，不能覆盖香橙派已有的飞行 catkin 工作区。详见 [[10_project_summary]]、[[06_todo_next]] 和仓库 docs/06_版本记录/C-6.0.0_合并记录.md。
- 长任务启动、批量变更前、阶段交接及交付前主动查询 Codex 五小时窗口（300 分钟）。剩余不足 10% 时停止开新批次，先保全现场、核验已做部分并交接；无法读取时明确说明，不把未回传的 B 工单当作已完成。此为主动检查流程，无后台监控。

这是 CleanScout 总项目聚合条目。详细工程记忆仍保留在各切片目录：

- [[01_Projects/cleanscout-rover-lower-firmware/README]]
- [[01_Projects/cleanscout-rover-orangepi-ai/README]]
- [[01_Projects/cleanscout-rover-vue3/README]]

本目录记录跨切片的总项目身份、公开成果证据、整车机械结构和个人站展示路由，避免把整车成果硬塞进某一个软件或固件切片。

## Quick Links

- [[00_project_brief]]
- [[04_awards_and_evidence]]
- [[05_mechanical_design_2026-07-12]]
