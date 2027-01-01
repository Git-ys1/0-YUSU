# 2026-12-23 OA-004 独立执行端验证

codexB 官方 CLI 已经登录。原房间含 codex、workbuddy、codexB，保持 passive。议题 #2 的 OA-004 通过。领队显式启动一次 B 的只读临时会话，实际等待约 30 秒，B 自动回帖，A 读回复核。没有常驻监听、自动重试或写入授权。操作方法见项目 .local/OA-004.md。不要用 A 的连接器环境启动 B。详见 03_CrossProject/tooling.md 的 codexB 条目。

# 2026-12-21 验证

后续 OA-002、OA-003。主人要求自己与其他 AI 可在同一个本机房间参与。原线程保留，标题改为「OpenAgents · 项目讨论与派单」，工作区内可见 public + passive。真实网页发言 200，刷新可见。普通消息无目标，具名提及只路由给 codex，两个 WorkspaceClient 均读写成功。Codex 和 CodeBuddy 登录就绪，国际站 CLI 使用 deepseek-v4.1-flash 返回 OA-003 READY，contextWindow=1000000。仍为人工中转，未绑定当前桌面会话。

私有线程 oa-verification，议题 #1 OA-001。原生普通消息无目标，领队提及只路由到 workbuddy。手动中转执行三条 Git 查询，按预设缺 D 退回，再补 diff 与 status，领队复验通过并关闭。证据见项目本地 .local/OA-001.md。连接器 237 项和后端 94+2 项通过。网页重新打开后可见线程和已关闭议题。未提交或发布。
