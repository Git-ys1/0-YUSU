# 排障记录

## Issue: 粒子图路径返回 HTML（已处理）

开发版遇到 PNG (Transparent) 目录可返回 200 的首页。检查响应类型，开发用 Vite 源目录，构建用同步目录。

## Issue: 底部操作区超出窗口（已处理）

原桌面版部分高度下操作区掉出首屏。回归检查视口高度、世界比例和底栏底边，特别是 1280×720、844×390。

## Issue: 后备模式 Boss 为占位方块（已处理）

用相同 Boss 状态分别检查两个后端。Canvas 改为复用原图，检查资源到达后的画面。

## Issue: 原生全屏授权（环境限制）

无头 Chrome 拒绝进入全屏，已验证拒绝反馈。正常桌面浏览器的原生切换仍待验证。

## Issue: 引擎类型检查（未改）

加入 core/engine.ts 后，boss/bosses/grantor.ts 的 BossSkillId 与 none 比较、weapons/acid.ts 的只读元组参数产生两处类型错误。对应文件与本轮开工前哈希一致。
