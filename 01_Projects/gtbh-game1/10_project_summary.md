# GTBH Game1 独立版摘要

## One-Page Summary
2026-12-20 完成独立 H5 射击游戏的二维像素美术与交互打磨。
内部名称保留 Game1，页面使用星海冒险 / STAR VOYAGE。
用户保留玩法策划权。当前工作没有变更 35 个受检查的逻辑及相关文件。

## Most Important Things
| 序号 | 要点 | 核实位置 |
|---|---|---|
| 1 | 操作反馈与战斗规则分层，未经用户决定不改技能、刷怪与阶段 | 00_project_brief.md |
| 2 | 两个后端共享精灵锚点，保持世界区 22:15 | render/arcade-art.ts |
| 3 | 生产和开发静态路径不同，要查图片真实响应 | render/pixi/materials/TextureFactory.ts |
| 4 | 用户边玩边改时分别使用稳定预览与开发服务 | 02_runbook.md |
| 5 | 自然游戏、模拟高压、开发结算的证据分开看 | 09_session_evidence.md |

## Final Shape
独立开场页、战斗 HUD、触控区、面板由 Vue 负责。
Pixi 和 Canvas 共用程序化图集、星点参数、Boss 资源清单。
本机可双击启动游戏.cmd 预览最近一次 H5 产物。

## Hard-Won Lessons
静态目录中含空格，uni 开发服务在本项目曾返回状态正常的 HTML。切到源路径后还要在发布目录复测。
Boss 数百帧不必全部阻塞开始页，首帧和完整序列均要单独验证。
自然运行 40 秒后出现武器选择，早期测试说明的 70 秒已纠正。

## Rules For Future Codex
先确认工作树再编辑，避免覆盖原有暂存与未提交内容。
原始数值、坐标、计分及决策由原引擎负责。
在当前局进行时不要重建正在使用的 dist/build/h5 目录。

## Memory Routing Audit
| Candidate Lesson | Route | Target File | Action | Evidence |
|---|---|---|---|---|
| Game1 范围与玩法边界 | project-only | 00_project_brief.md | kept | 本次用户指示 |
| uni 当前资源路径差异 | project-only | 05_known_issues.md | kept | 两种服务器响应 |
| 两端口试玩流程 | project-only | 02_runbook.md | kept | 5193、5194 与备用 5195 |
| 独立项目索引 | map only | 06_Maps/project-map.md | written | 工程目录与本次会话 |
| 真机全屏、完整通关 | deferred | 06_todo_next.md | pending | 无头环境与合成状态的限制 |
| 第二世界及防御追加授权 | project-only | 04_progress.md | implemented | 工程 PLAN26 v1.1 和试玩记录，后续另定怪物案 |

## Remaining Risks
无头浏览器未验证原生全屏成功切换。高密度渲染通过无法证明各设备持续帧率。
2026-12-21 已处理旧类型检查问题，第二世界按暂定怪物配置通过固定配装测试，平衡性仍需实测。
