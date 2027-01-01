# 已知边界

2026-12-21 自托管网页访客可以查看机器创建的私有房间，但实际用网页发送普通消息返回 401 private_thread。见 workspace/backend/app/mods/workspace_mod.py 的 private_thread 判定。主人同意后改为本工作区可见，未对外开放。后续验证务必从网页发送并刷新。CodeBuddy 国际站曾经在代理下 TLS 断开，直连成功。CLI 用项目专属 NO_PROXY，浏览器有独立代理配置。Windows 临时域名例外已经还原。见项目 .local/README.md。

当前 develop 能在创建时写 masterAgent，切换旧 Master 模式被拒绝。passive 控制提及，未强制工单 ID、转派、文件范围和主人审批。CodeBuddy 适配器正常执行含 -y，失效恢复可能重跑。CLI 未登录时桌面版仍可工作。看 result 帧，不只看退出码。证据见 docs/agents/codebuddy.md、packages/agent-connector/src/adapters/codebuddy.js、workspace/backend/app/mods/workspace_mod.py。
