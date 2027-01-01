# 10 项目总结 + Memory Routing Audit

2026-10-30 首次入库。2027-01-01 补齐[北京赛区甲组一等奖证书](../../07_PersonalSite/media/raw/awards/cumcm-2026-beijing-first.jpg)，用户确认国家评阅结束，未获国家级奖项。工程证据见本目录各文件与项目原目录。

## 最重要的 7 件事

1. **LaTeX 统一格式 + 数字宏化 + 一键编译闭环**是本次论文工程的最大效率来源：格式问题集中修模板，数字只来自 `numbers.tex`（report.py 自动生成），改完 `build_paper.ps1` 直接出 PDF。证据：`02_runbook.md`、`MathModel\tools\build_paper.ps1`。
2. **本机具备完整 LaTeX 环境**：TeX Live 2026（XeLaTeX + ctex + gbt7714），中文论文编译零障碍。证据：`F:\AcademicHub\texlive\2026`。
3. **页数合规靠"结果后置附录"**：12 张指定日期表 + Shapley 图 + 压力测试图全部移入附录 B，正文从 31 页压到 30 页红线内；附录不限页是官方给定的安全区。证据：`03_decisions.md` D2/D3、`5MakeModel.tex`。
4. **Skills 生态实战验证**：BZD 16 项六阶段流程 + MathModelAgent + Humanizer-zh + paper-toolkits 完成读题、评审、格式自查、去 AI 味、DOI 核验；清单与路径见 `04_skills_inventory.md`。
5. **多智能体协作必须有"唯一编辑目录"**：多个 AI/副本并行时，所有热修复只落在 `MathModel\paper\texfile\`，其余目录一律不碰，避免白改。证据：`05_known_issues.md` #3。
6. **最贵的坑是浮动体与页数**：附录表格漂移进代码区（`\clearpage`/`[H]` 解决）；PDF 锁、自动生成物被覆盖、摘要超 1 行，均为编译闭环里的高频坑。证据：`05_known_issues.md`。
7. **结题阶段"冻结 + 整体更换"**：提交版 V2 冻结后，代码重构回流只换 `paper\` 与外层 PDF，其余文件不动，保证提交一致性。证据：`03_decisions.md` D9。

## Memory Routing Audit

| Candidate Lesson | Route | Target File | Action | Evidence |
|---|---|---|---|---|
| 本机 TeX Live 2026 + XeLaTeX 工具链 | cross-project tooling | `03_CrossProject/tooling.md` + `06_Maps/tool-map.md` | written | `F:\AcademicHub\texlive\2026\bin\windows\xelatex.exe` 实际编译 142 页论文 |
| LaTeX 宏化 + 一键编译闭环工作流 | cross-project pattern | `03_CrossProject/patterns.md` | written | `build_paper.ps1` 四步链路 + `numbers.tex` 全程使用 |
| 本机 LaTeX 能力事实 | global learning | `02_GlobalMemory/LEARNINGS.md` | written | 首次入库，LRN-20261030-001 |
| 页数口径（摘要不计/AI+参考文献计入） | project-only | `02_runbook.md` | kept | 2026 国赛官方口径，他赛不适用 |
| 附录三区结构与结果后置 | project-only | `03_decisions.md` D2/D3 | kept | 依赖本赛官方"附录不限页"规则 |
| 浮动体 `\clearpage`/`[H]` | cross-project pitfall | `03_CrossProject/pitfalls.md` + `06_Maps/pitfall-map.md` | written | 附录表格漂移实测 |
| Skills 六阶段清单 | project-only | `04_skills_inventory.md` | kept | 路径与用途仅对本项目与数模类任务有效 |
| paper-search 技能路径 | pending | `06_todo_next.md` | pending | 8Reference.tex 注释提及，全局目录未见，待用户确认 |
| 唯一编辑目录 / PDF 锁 / 自动生成物覆盖 | project-only | `05_known_issues.md` | kept | 与项目目录结构强绑定 |
