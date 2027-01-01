# 04 Skills 清单：26 国赛涉及的全部 Skills

登记依据：`F:\AcademicHub\000资料相关\数模\26国赛\docs\Skills调用与安装登记.md`、`docs\verification\skills-installed.json`（安装清单）与 `skills-validation.json`（验收）。全局安装目录：`F:\AcademicHub\.codex\skills`；项目内源码副本：`skill-sources\`。

## A. BZD 数模 Skills（16 个，已装全局）

- **安装位置**: `F:\AcademicHub\.codex\skills\bzd-*`
- **源码副本**: `F:\AcademicHub\000资料相关\数模\26国赛\skill-sources\bzd-math-modeling-skills`
- **来源**: github.com/BZDmathclub/bzd-math-modeling-skills @ commit `332d55c2`
- **能做什么**: 国赛六阶段全流程（读题→思路→求解写作→九项内容自查→格式自查→综合评审）

| Skill | 能做什么 |
|---|---|
| `bzd-modeling-workflow` | 六阶段总控入口 |
| `bzd-problem-translator` | 题面逐句解释、条件与任务映射 |
| `bzd-modeling-ideas` / `bzd-model-dictionary` | 建模路线、候选模型比较、模型适用条件 |
| `bzd-problem-restatement` | 问题重述生成/检查双模式 |
| 九项内容自查：`bzd-abstract-checker`、`bzd-problem-analysis-checker`、`bzd-model-assumption-checker`、`bzd-symbol-notation-checker`、`bzd-model-solution-checker`、`bzd-reference-appendix-checker`、`bzd-ai-usage-disclosure`、`bzd-paper-aigc-auditor` | 摘要/问题分析/假设/符号/求解/参考文献与附录/AI披露/AIGC 痕迹逐项检查 |
| `bzd-paper-format-checker` | 格式与匿名性自查（本项目产出 `000提交处\最终审阅\V1格式自查报告（bzd-paper-format-checker）.md`）|
| `bzd-review-paper` | 全篇经验评分、问题优先级（本项目产出审阅报告 review-提交版V1.md）|
| `bzd-cumcm-school-awards` | 历年获奖与学校数据（本地数据，需核验口径）|

## B. MathModelAgent（9 个 Skill + `_references`，已装全局）

- **安装位置**: `F:\AcademicHub\.codex\skills\1start-mathmodel`、`2analysis-modeling`、`3coding-visual`、`4drawio`、`5writing`、`6verity`、`doctor`、`mathmodel-figure-templates`、`typst-author`、`_references`
- **源码副本**: `F:\AcademicHub\000资料相关\数模\26国赛\skill-sources\MathModelAgent`
- **来源**: github.com/jihe520/MathModelAgent
- **能做什么**: 完整数模工程总控（六步：启动/分析建模/编码绘图/drawio/写作/核验）；`mathmodel-figure-templates` 给图表模板；`typst-author` 是 Typst 路线（本项目实际采用 XeLaTeX，未启用）。
- **项目内实际落地**: 根目录 `AGENTS.md` 中的 `/mma-paper` 论文工作流 + `.mathmodel/paper/config.json`（模板字段与队伍档案，`builtin` 模板定位到 `mma-paper/assets/template/<id>/`）。

## C. Humanizer-zh（1 个，已装全局）

- **安装位置**: `F:\AcademicHub\.codex\skills\humanizer-zh`
- **源码副本**: `skill-sources\Humanizer-zh`（github.com/op7418/Humanizer-zh）与 `skill-sources\humanizer-academic-zh`（含 `SYSTEM_PROMPT.md` 的 25 条 AI 味模式清单）
- **能做什么**: 学术中文润色、去 AI 味；保留事实、引用与真实 AI 披露，不生成虚假人工核验记录。

## D. paper-toolkits（项目内写作提示词库）

- **路径**: `F:\AcademicHub\000资料相关\数模\26国赛\skill-sources\paper-toolkits`
- **能做什么**: 写作润色规则集——`prompts/writing/02-polish.md`（12 条润色规则）、`03-deai.md`（6 类 AI 特征自查）、`05-verify.md`（参考文献 DOI 核验）。

## E. scientific-writing（项目内模板库）

- **路径**: `F:\AcademicHub\000资料相关\数模\26国赛\skill-sources\scientific-writing`
- **来源**: davila7/claude-code-templates 下载
- **能做什么**: 科技写作通用模板与规范参考。

## F. 其他实际用到的能力

| 能力 | 位置 | 用途 |
|---|---|---|
| 参考文献 DOI 反查 | 记录于 `texfile\8Reference.tex` 头注释（paper-search Skill）；全局技能目录未见同名项，**路径待补** | book.bib 18 条按真实 DOI 生成 |
| `docs\Skills调用与安装登记.md` | 项目 `docs\` | 本次技能安装/验收/边界的总登记 |
| `tmp\format2026.txt` | 项目 `tmp\` | 2026 官方论文格式规范全文（页数、边距、匿名、附录等）|
