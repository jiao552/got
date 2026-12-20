# Neon Drop · 荒原回响

一款原创的第一人称生存射击网页游戏，使用 Three.js 渲染，无需后端即可游玩。

## 玩法

- 在霓虹废墟中清除敌人，目标是击倒 5 个威胁。
- 安全区会周期性收缩，离开安全区会持续损失生命。
- 自动步枪支持换弹、护甲、冲刺、动态缩圈与命中反馈。
- 桌面端使用 WASD、鼠标瞄准、鼠标左键射击、R 换弹、Shift 冲刺。
- 移动端使用左侧虚拟摇杆、右半屏拖动视角、右下 FIRE、换弹与冲刺按钮。

## 本地运行

直接用静态服务器打开项目目录即可，例如 VS Code Live Server 或任意静态托管服务。Three.js 通过 jsDelivr 加载，因此首次打开需要网络连接。

## GitHub Pages

仓库包含 `.github/workflows/pages.yml`。推送到 `main` 分支后，GitHub Actions 会自动发布 Pages 站点。
