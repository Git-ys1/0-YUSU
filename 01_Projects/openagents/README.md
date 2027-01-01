# OpenAgents 本机协作

首次验证 2026-12-21。接手先读本机 F:\Project\OpenAgents\.local\README.md 和 LEAD.md。别把 .local 目录同步出去。

[范围](00_project_brief.md) · [原版结构](01_architecture.md) · [启动](02_runbook.md) · [决定](03_decisions.md) · [进度](04_progress.md) · [限制](05_known_issues.md) · [下一步](06_todo_next.md)

## Memory Routing Audit

| Candidate Lesson | Route | Target File | Action | Evidence |
|---|---|---|---|---|
| 原生 passive 和主角色边界 | project-only | 05_known_issues.md | kept | workspace/backend/app/routers/workspaces.py 与 OA-001 |
| 当前账号的自动接通 | deferred | 06_todo_next.md | pending | runtimes 显示 login_required |
| 新项目导航 | map only | 06_Maps/project-map.md | updated | 项目首次接入 |
