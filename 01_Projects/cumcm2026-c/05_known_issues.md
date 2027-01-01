# 05 已知坑点（不要重复踩）

1. **PDF 阅读器占用**：编译时 `xdvipdfmx:fatal: Unable to open "document.pdf"`。编译前必须让用户关闭阅读器。
2. **附录浮动体漂移**：`[htbp]` 表格在无正文压制的附录里会漂到代码区中间。小节前 `\clearpage`，或单表图用 `[H]`。
3. **热修复写错目录**：项目存在 `MathModel\delivery\`、`WorkBuddy\` 等多份历史副本；唯一编辑目录是 `MathModel\paper\texfile\`，写错会白改。
4. **提交 README 风格**：提交材料里的 README 只写客观说明（V1 风格），不要写更新日志。
5. **自动生成物手改被覆盖**：`numbers.tex`、`generated\*.tex`、`paper\code\*.py` 每次构建都会重新生成；改源头（solve/report.py、sync_code.py FILES）而不是产物。
6. **页数红线需实测**：正文 30 页、摘要 1 页必须编译后用 PyMuPDF/pypdf 实测各节落页，不能靠日志推断。`tmp\pylibs` 有现成 pypdf/PyMuPDF。
7. **摘要超页**：只删字，不动行距（模板格式）。
8. **工程名不得进论文**：正文、附录代码字符串、生成文件头注释都不能出现 MathModel 等字样；代码字符串里的也要清（如 paper_tables.py 的生成头）。
9. **沙箱终端不可用**：本工作区终端命令需非沙箱执行；PowerShell 中文乱码时用 `python -c` + `sys.stdout.reconfigure(encoding='utf-8')` 输出。
10. **页数口径争议**：官方口径是"摘要页不计、AI 声明与参考文献计入正文"，以此为唯一标准。
