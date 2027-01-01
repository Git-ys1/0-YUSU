# 本机 Codex A 领队与 codexB 执行

## 主人查看与接手

CB-301 起派单保留 B 原生会话。工单 task 前 40 字优先写清任务，不放隐私。B 终端启动器旁双击 `codexB-全部聊天.lnk`，或在 B 的 PowerShell 输入 `codex resume --all --include-non-interactive`。普通 /resume 的 All 只放宽目录筛选。按工单号搜索，Ctrl+T 预览。先让 A 暂停后续派单并确认原任务已停止，再回车选择 Use session directory 接续。已接管时 A 不再派新单，直到主人明确交还。恢复前核对目录和权限，原任务的沙盒模式不保证延续。无实时同步或强制交接。原生历史由 B 保存，不复制聊天或修改数据库。

验收 CB-302 在原生列表选择原目录后，追问得到 CB-302 和 900。离线 154 项通过。result.md 有 UUID 时也可在 B 的原项目目录直接 codex resume 加 UUID。旧临时会话不能补回。

主人交办当前项目的实施工作并说“你来决定”时，Windows A 可代主人在原任务范围内给 B 派单。其他项目仍只读。先读 [codexb-dispatch 技能](../.agents/skills/codexb-dispatch/SKILL.md)，即使会话尚未发现新增技能也可直接照做。B 不调用本流程。无需 OpenAgents、插件、定时器或人工转发。

## A 创建工单

在 A 的 PowerShell 7 中按实情替换示例，命令工具 workdir 必须指向本次主人交办的 A 实际项目目录。B 直接在此目录操作同一份工作树和项目内工具链，不复制项目。账号、个人目录、缓存与数据库仍属于 B。派单结束即终止本次授权，B 交互窗口不获得常驻写权限。只使用用户信任、已授权的项目，先排查项目级配置、危险测试副作用及并行改动。默认只读，确需写入改用 workspace-write。命令行不要带凭证。不要把脚本点入当前环境。

```powershell
$root='F:\AcademicHub\codexB\Projects\Dispatch'
$project=(Get-Location).ProviderPath
$id='CHECK-'+[guid]::NewGuid().ToString('N')
$ticket="$root\tickets\$id.json"
$job=[ordered]@{
    id=$id
    assignee='codexB'
    project=$project
    mode='read-only'
    task='仅核对 README.md 一级标题数量，禁止修改、联网、转派、提交。'
    files=@('README.md')
    tests='(Select-String -LiteralPath ./README.md -Pattern "^# ").Count'
    acceptance='报告命令、退出码和数量。未能读取则报告阻塞。'
}
$job | ConvertTo-Json -Depth 5 | Set-Content -LiteralPath $ticket -Encoding utf8NoBOM
& 'C:\Program Files\PowerShell\7\pwsh.exe' -NoProfile -NonInteractive -File "$root\Invoke-CodexB.ps1" -Project $project -Ticket $ticket -TimeoutSec 1800
if ($LASTEXITCODE -ne 0) { throw "派单异常 $id，先核对现场" }
Get-Content -LiteralPath "$root\runs\$id\result.md" -Encoding utf8
```

## 等待与交接

入口要求 A 桌面环境的 CODEX_HOME 为 F:\AcademicHub\.codex 且存在非空 CODEX_THREAD_ID。只支持 F:\Project 和 F:\AcademicHub 下的具体授权目录，排除私有路径、codexB 自身目录及链接。工单文件名必须是 ID.json，UTF-8，最多 64 KiB，ID 限 1 至 64 位 ASCII 字母数字、下划线或短横线，首位字母数字。仅用示例八字段。files 是非空相对文件路径数组，无通配符。项目不符合条件时如实报阻塞，不能伪造标记。调用环境检查防误用，不能证明用户授权，A 必须亲自核对聊天。不要让不同会话同时写父子目录或同一工作树。

运行目录为 runs/<id>/，status.json 显示 running、failed 或 pending-review。超时 124，其他失败通常为 2。若回复声称未完成，即使 pending-review 也要按阻塞处理。授权只覆盖当前任务，不得把授权条件改成永久信任目录。A 收到停止指令后取消本次调用并确认子进程停止，不能按名称结束其他 Codex 进程。

A 通过命令工具启动上面的子进程，长等同一工具会话。B 完成后脚本返回，A 在当前轮继续验收。无定时模型轮询。工单和验收记录保存在本机 tickets，交付在 runs，均不进项目仓库或共享知识库。A 应把验收写入 tickets 下同 ID 的 .review.md，下一单摘要包含上一阶段结论和相关产物路径。A 中断时恢复后先看同一 ID 的状态和文件，不能仅凭文件存在判断完成。没有离线唤醒、配额自动转移或自动合并。

B 的独立登录、历史和数据库沿用本机 Start-CodexB.ps1。此流程不接管交互终端。同一 Windows 用户下，文件清单、禁止提交、不得联网和领队角色仍依赖指令、环境与复核。仅对可信项目使用。超时和失败不会回滚文件，先检查差异再决定是否补正。
