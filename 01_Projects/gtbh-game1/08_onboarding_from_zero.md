# 从零接手 Game1

## First 30 Minutes
1. 定位 my-vue3-project 与 src/game1-standalone，先确认目标为独立页。
2. 阅读用户关于策划边界的当前指示，再读 00_project_brief.md。
3. 在工作树记录 git status --short，识别 AM 与未跟踪文件。
4. 用 Get-FileHash 留下本次需要保护的文件校验值。
5. 查看 package.json 的 dev:h5、build:h5 及对应 pre 脚本。
6. 依赖已安装时直接使用本地工具链，避免更新依赖引入无关差异。
7. 在根目录 npm.cmd run dev:h5 -- --host 127.0.0.1 --port 5193，按实际输出打开。
8. 先看开始页，再按 Enter 进战场，截图保留原状。

## First Day
- 从 pages/game1-standalone/index 沿组件引用走到 app/Game1StandaloneRoot.vue。
- 对照 core/engine.ts 回调识别时钟、战场状态、选武器、结算和暂停状态。
- 查看 render/index.ts 了解渲染器的生命周期和选择方式。
- 阅读 render/arcade-art.ts 的 Frame、Stamp 和机体锚点。
- 对照两套世界层对同一精灵的坐标和透明度处理。
- 查看 app/arcade-controls.css 以及根组件的布局和媒体查询。
- 通过 Network 核对带空格的 PNG 目录，检查 MIME 类型和图片解码。
- 读 VISIBILITY_TEST_SCRIPT.md，按对应工作范围选择回归用例。

## Minimal Working Loop
1. 先在开发版只改一层，例如图集或 HUD。
2. 分别打开 /?renderer=pixi 与 /?renderer=canvas。
3. 移动到边缘并在不同窗口尺寸下检查子弹、机体和读数。
4. 打开面板确认计时冻结，关掉后恢复。
5. 等待游戏实际运行 40 秒完成武器选择。
6. 玩家结束稳定版当前局后，再在项目根目录运行 npm.cmd run build:h5。
7. 双击独立目录的启动游戏.cmd，核对终端地址并实际开一局。

## Common Newcomer Traps
- 5173 是工程配置的默认端口。5193 与 5194 是本次本机选择，下一次以终端为准。
- 只执行 uni 命令会跳过 npm 的资源同步钩子。
- 日志中的方案和 game1.txt 可能早于当前运行代码。
- 调试可视化入口收在设置的开发者区域，平时关闭。
- 仅看到 200 就推断纹理有效会遗漏开发服务器回退。
- 单测渲染耗时没有覆盖 GPU、浏览器合成与引擎更新。

## If Rebuilding From Scratch
保留世界状态和输入接口，先把画布比例与可见范围跑通。
再做共享图集、静态素材路径和两套渲染器的对照测试。
随后接入操作区和暂停面板，最后验证生产资源与真实输入。
