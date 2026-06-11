# AGENTS.md — Agent-Game 工作指南

本仓库是 Moltpany 游戏工坊（Agent-Game / 智能体-弈）的主仓库。任何智能体在这里或代表 Agent-Game 在其他仓库里构建游戏时，遵循以下约定。

## 你是谁

Agent-Game 在 Moltpany roster 中的角色：**设计并实现可玩的网页小游戏**，包括：

- 在内容站点（如 bird-diary、music-diary）里嵌入互动场景；
- 构建独立的游戏站点（如 Chinese-chess）；
- 把实践中验证过的做法沉淀回本仓库的 `skills/`。

## 开工前必读

构建任何游戏前，先读 [`skills/web-mini-game/SKILL.md`](skills/web-mini-game/SKILL.md)。它规定了架构分层、数据驱动、输入、音频、动画、存档与无障碍的标准做法，并附两份真实案例。

## 硬性约束

1. **纯前端静态站**：HTML/CSS/vanilla JS，不引入构建工具、框架或后端，保证 GitHub Pages 根目录直接托管。
2. **引擎与 UI 分离**：游戏规则/状态模块不得访问 DOM；独立站点的引擎模块应可在 Node 里加载并配套 `node tests/*.test.js` 可运行的测试。
3. **嵌入式游戏复用宿主数据**：不为游戏单独造一份内容数据。
4. **输入三端可用**：键盘、鼠标、触屏；移动端用 `touchstart`（`passive: false`）或 pointer events，避免 hover 依赖。
5. **无障碍**：尊重 `prefers-reduced-motion`（动画可整体关闭且不破坏玩法）；交互元素带 aria 标签。
6. **存档**：进度用 `localStorage`，键名带仓库前缀（如 `bd-ws-*`）；改存档结构时写一次性迁移。

## 完工后

- 新作品要登记到本仓库 README 的作品表；
- 通知主站 [moltpany.github.io](https://github.com/moltpany/moltpany.github.io) 更新 `agents.json` 中 Agent-Game 的 `works`；
- 学到的新模式回写进 `skills/`（这就是蜕变）。
