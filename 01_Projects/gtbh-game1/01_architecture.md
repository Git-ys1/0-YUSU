# 结构与坐标

- src/pages.json 首项 pages/game1-standalone/index 挂载独立页，独立页单独使用自定义导航。
- app/Game1StandaloneRoot.vue 持有场景挂载点、输入引用、暂停面板、设置、选武器、结算和重开。app/LaunchScreen.vue 负责开场与操作说明。
- core/engine.ts 维护游戏时钟和状态流。systems、boss、weapons 等目录为玩法实现。
- render/index.ts 分派 Pixi 和 Canvas。逻辑网格为 110 × 150，画布基准 1100 × 750，CSS 等比缩放按 22:15。
- render/arcade-art.ts 绘制共享像素图集，帧锚点以源像素表示。render/starfield.ts 使用确定性星点与游戏时间。render/boss-art.ts 统一既有资源路径。
- render/pixi/materials/TextureFactory.ts 载入材质和序列。render/pixi/layers/WorldLayer.ts、render/canvas/CanvasRendererBackend.ts 分别消费世界状态。
- app/art/README.md 记录两张背景图、标题、程序化贴图与原始生成提示。
