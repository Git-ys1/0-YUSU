# 启动与回归

在 my-vue3-project 目录运行命令。当前机已安装依赖，使用 Windows PowerShell 的 npm.cmd。全新检出需要先按 package-lock 安装依赖。

1. 游玩最近构建时双击 src/game1-standalone/启动游戏.cmd。首次没有 dist/build/h5/index.html 时自动执行 npm.cmd run build:h5。保持窗口运行。默认仅监听 127.0.0.1:5194，占用时 Vite 自动换端口。
2. 开发使用 npm.cmd run dev:h5 -- --host 127.0.0.1 --port 5193。开发版会热更新。用户正在试玩稳定版时，不要覆盖 dist/build/h5。
3. 两局之间运行 npm.cmd run build:h5 刷新构建。两个 npm 生命周期钩子会调用 scripts/sync-game1-assets.mjs。
4. 测试查询串放在 # 前。分别试 /?renderer=pixi 和 /?renderer=canvas。按 Enter 开始，WASD 或方向键移动。
5. 细项参照工程 VISIBILITY_TEST_SCRIPT.md。确认开局、两侧边缘、暂停、40 秒选武器、状态图标、重开和窄屏布局。
6. 类型检查用已安装的 TypeScript 5.9.3，在独立目录运行 tsc --noEmit --target es2020 --module esnext --moduleResolution bundler --lib dom,es2020 --skipLibCheck --types vite/client render/index.ts。
