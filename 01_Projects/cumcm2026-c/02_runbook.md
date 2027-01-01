# 02 Runbook：LaTeX 统一格式 + 宏化 + 反复编译出 PDF

核心经验：**论文格式全部交给 LaTeX 模板统一管理，正文数字全部宏化，改完就跑一键编译直接得到 PDF。**

## 1. 本机 LaTeX 事实

- TeX Live 2026 已安装：`F:\AcademicHub\texlive\2026`，可执行文件在 `F:\AcademicHub\texlive\2026\bin\windows`（`xelatex.exe`、`bibtex.exe`）。
- 中文论文用 **XeLaTeX**（ctex 宏包），参考文献用 `natbib` + `gbt7714-numeric`。
- 页面几何由模板类统一设置（本项目 cumcmthesis.cls：四边 25mm）。

## 2. 格式统一化

- 单一入口 `document.tex`（导言区 + 各章 `\input`），正文按章拆文件 `texfile\1abstract.tex` … `9Appendix.tex`；格式问题只改模板类或入口，不逐章手调。
- 所有数字宏化：`numbers.tex` 只由 `solve/report.py` 从计算结果自动生成（如 `\newcommand{\QoneCost}{35126.95}`）；正文引用宏，绝不手写数字。`tools/check_macros.py` 在编译前校验每个引用宏已定义。
- 自动生成物不手改：`numbers.tex`、`generated\q2/q3/q4_required_tables.tex`（每次构建会被覆盖）。
- 附录三区结构：A 支撑文件目录 / B 模型计算结果（纯表图、无文字）/ C 完整代码（C.x 标题标注 solve/ 分组路径）。

## 3. 一键编译链路

`MathModel\tools\build_paper.ps1`（PowerShell）：

```text
sync_code.py   →  将 solve/ 各模块生成去注释附录代码副本到 paper/code/
report.py      →  从计算结果重新生成 numbers.tex 与 generated/*.tex
check_macros.py→  检查 texfile 引用宏均已定义
xelatex ×3 + bibtex  →  生成 document.pdf
```

- 编译前必须关闭 PDF 阅读器，否则 `xdvipdfmx:fatal: Unable to open "document.pdf"`（文件锁）。
- 每次编译后用 `pypdf/fitz` 实测页码，不要只看页数日志。
- 浮动体控制：附录里 `[htbp]` 表格会漂移进代码区；每个小节前加 `\clearpage`，或单图表用 `[H]`（float 宏包）钉死。

## 4. 页数口径（2026 国赛）

- 摘要专用页：**≤1 页**（含标题与关键词），页码从此页从 1 连续编号。
- 正文：**≤30 页**，含 AI 工具使用声明与参考文献，**摘要页不计**。
- 附录：**页数不限**（完整代码全部打印）。
- 电子版 PDF ≤20MB，第一页必须是摘要页，不含承诺书/编号页；四边距 ≥2.5cm。
- 摘要压页只删字，不动行距（模板格式）。

## 5. 提交材料结构

```text
提交版V2\
  不确定源荷下微网购电—储能协同调度与滚动优化.pdf   ← 论文电子版（外层）
  支撑材料\
    AI工具使用详情.pdf
    paper\   （texfile + book.bib + numbers.tex + generated + code + figures）
    solve\   （01_parameters_io … 07_figures 七组 + layout.py + __init__.py）
    results\ （result1~result4-3.xlsx）
    tools\
```

- 支撑材料打 ZIP ≤20MB。
- 论文与支撑材料中不得出现工程名（如 MathModel）等与身份/工具链绑定的字样。
