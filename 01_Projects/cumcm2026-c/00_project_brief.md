# 00 项目定位与结果

## 定位

2026 高教社杯全国大学生数学建模竞赛 C 题《微网与外部电网电力调控策略》参赛工程：
论文写作、求解代码、结果核验、多智能体协作（Codex / ChatGPT / DeepSeek / AutoMM / WorkBuddy 等）与最终提交材料。

## 结果

- 北京赛区甲组一等奖，见[获奖证书](../../07_PersonalSite/media/raw/awards/cumcm-2026-beijing-first.jpg)。曾被推荐国家评阅，最终未获国家级奖项（用户于 2027-01-01 确认）。
- 最终提交版：`F:\AcademicHub\000资料相关\数模\26国赛\000提交处\提交版V2\`
  - 外层论文 PDF：`不确定源荷下微网购电—储能协同调度与滚动优化.pdf`（约 142 页，正文 30 页红线内）
  - 支撑材料：`paper\`（LaTeX 源码 + 附录代码副本 + 图表）、`solve\`（七组分类求解代码）、`results\`（5 个工作簿）、`tools\`、`AI工具使用详情.pdf`

## 技术栈

- 建模求解：Python 3.12 + SciPy/HiGHS（LP/MILP）
- 论文：LaTeX（cumcmthesis 模板类 + XeLaTeX + natbib/gbt7714-numeric）
- 数字宏化：`numbers.tex` 由 `solve/report.py` 从计算结果自动生成，正文不手写数字
- 附录代码同步：`tools/sync_code.py`（去注释副本）+ `tools/check_macros.py`（宏检查）+ `tools/build_paper.ps1`（一键编译）

## 阶段

1. 建模与求解（四问 + 消融/Shapley/压力测试/禁止售电敏感性）
2. 论文撰写与多轮润色（humanizer / de-AI）
3. 格式与页数合规（摘要 1 页、正文 30 页、附录不限页）
4. 审阅迭代（bzd-review-paper、格式自查、数模加油站意见）
5. 提交版 V1 → V2 打包（已冻结，只换 paper 与外层 PDF）
