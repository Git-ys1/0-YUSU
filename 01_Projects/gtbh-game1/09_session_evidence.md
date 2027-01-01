# 本轮可复核证据

会话 ID 为 01a2936c-0ca7-7cb0-b630-07f1c8ae8676，2026-12-20。
工作目录为 my-vue3-project/src/game1-standalone。
仅引用本次工程会话、现场文件和本轮测试产物。未导入其他会话的正文。
本地可视化目录后缀为 2026/12/20/01a2936c-0ca7-7cb0-b630-07f1c8ae8676。
- before.txt 保存开始时工作树状态。
- logic.xml 保存 35 个核心文件的开工前哈希。
- 使用 Compare-Object 对比 Path 和 Hash，未得到差异行。
- build-final.log 末尾有 DONE Build complete。
- render/index.ts 独立使用 TypeScript 5.9.3 检查返回 0。
- 合并 core/engine.ts 返回 TS2367 与 TS2345，详见 05_known_issues.md。
- output/playwright/beforeFight.png 记录原战斗页面。
- start-final.png 记录产物开场页。
- combat.png 记录正常运行中的战场。
- choice.png 记录游戏时间 40 秒时的选择面板。
- solar.png 记录选中烈阳后的游戏。
- touch2.png 为模拟触控的横屏检查。
- portrait.png 记录竖屏开始页。
- result.png 使用现有开发入口触发结算。
- pixi-density.png 和 canvas-density.png 记录合成高密度场景。
- pixi-boss.png 和 canvas-boss.png 记录合成 Boss 场景。
- Star-Voyage.mp4 为稳定版正常运行的无声剪辑，约 18 秒。
- 首次预览核对独立特效图片 URL 计数为 515，响应类型为图片。
- 1920×1080、1280×720、1024×768、844×390、390×844、1366×768、1440×900 均检查了比例与底栏。
- 5194 已占用时单独启动脚本选用 5195，自动浏览器测试按 Enter 后读到 199.5 s。
- 自动测试中禁用启动器的系统浏览器弹出，另用 Chrome 访问，未验证用户系统默认浏览器关联。
