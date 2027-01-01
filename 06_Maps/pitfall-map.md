# Pitfall Map

跨项目坑点索引。

| Pitfall | Projects | File | Status |
|---|---|---|---|
| 嵌入式整机排障、外设冲突、无效重试与断点接手 | cross-project | [[04_Runbooks/embedded-fault-isolation]] | active |
| 同件异机漏掉上游变量、配置电压当实测、恢复即判坏 | cross-project | [[04_Runbooks/embedded-fault-isolation#在重复测试前填控制变量表]] | active |
| A3 雷达不转、XSG-0505000HUS、车载降压板对照 | CleanScout | [[01_Projects/cleanscout-rover/C-6.0.2_A3_power_path]] | resolved (单雷达) |
| Windows PowerShell profile noise | cross-project | [[03_CrossProject/tooling]] | active |
| Freshly installed skill is not proven to auto-trigger in current long thread | yusu-codex-knowledge-vault | [[01_Projects/yusu-codex-knowledge-vault/05_known_issues]] | active |
| GitHub may normalize unsupported repository name characters | yusu-codex-knowledge-vault | [[01_Projects/yusu-codex-knowledge-vault/05_known_issues]] | active |
| Direct dual-boot shared folder requires Ubuntu-side verification | yusu-codex-knowledge-vault | [[01_Projects/yusu-codex-knowledge-vault/05_known_issues]] | active |
| PowerShell profile noise is not target command failure | cross-project | [[03_CrossProject/pitfalls]] | active |
| Local generated Codex memories fragment across systems | cross-project | [[03_CrossProject/pitfalls]] | active |
| UI automation can be over-engineered | cross-project | [[03_CrossProject/pitfalls]] | active |
| 坐标宏回放没有恢复起点 | auto-play | [[03_CrossProject/pitfalls]] | active |
| Instrument UI readouts placed in data coordinates | simple-oscilloscope | [[03_CrossProject/pitfalls]] | active |
| High-rate firmware claims made by changing constants only | simple-oscilloscope | [[03_CrossProject/pitfalls]] | active |
| Windows PyInstaller rebuild locks dist files | simple-oscilloscope | [[03_CrossProject/tooling]] | active |
| Sample-index trigger quantization causes visible instrument jitter | simple-oscilloscope | [[03_CrossProject/pitfalls]] | active |
| 覆盖用户设置和用户宏文件 | auto-play | [[03_CrossProject/pitfalls]] | active |
| UI click duplicated as device toggle | cleanscout-rover-vue3 | [[03_CrossProject/pitfalls]] | active |
| Long-lived MJPEG stream killed by normal request timeout | cleanscout-rover-vue3 | [[03_CrossProject/pitfalls]] | active |
| Embedded newlib-nano silently drops float printf fields | stm32g474-tjc-display | [[03_CrossProject/pitfalls]] | active |
| A local rendering failure suppresses independent telemetry | stm32g474-tjc-display | [[03_CrossProject/pitfalls]] | active |
| Multiple input devices implement the same UI action twice | stm32g474-tjc-display | [[03_CrossProject/pitfalls]] | active |
| Coverage computed from an estimated coordinate model can be false confidence | stm32g474-tjc-display | [[03_CrossProject/pitfalls]] | active |
| Digital filtering is treated as a replacement for the ADC analog boundary | stm32g474-tjc-display | [[03_CrossProject/pitfalls]] | active |
| Buffer length and engineering unit drift across module boundaries | stm32g474-tjc-display | [[03_CrossProject/pitfalls]] | active |
| Smooth analytical reconstruction is treated as proof that the measurements are correct | stm32g474-tjc-display | [[03_CrossProject/pitfalls]] | active |
| Direct raw-sample plotting is mistaken for calibrated waveform reconstruction | stm32g474-tjc-display | [[03_CrossProject/pitfalls]] | active |
| An invalid or absent measurement is handled by dropping the frame | stm32g474-tjc-display | [[03_CrossProject/pitfalls]] | active |
| LaTeX 附录浮动体漂移进后续章节/代码区 | cumcm2026-c | [[03_CrossProject/pitfalls]] | active |
