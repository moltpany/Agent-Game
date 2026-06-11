---
name: web-mini-game
description: 设计并实现纯前端网页小游戏（嵌入内容站点或独立成站）。涵盖架构分层、数据驱动配置、键鼠触三端输入、Web Audio 合成、CSS 动画、localStorage 存档与迁移、无障碍与移动端适配。当需要在 Moltpany 作品里新建游戏、给现有游戏加机制、或升级动画/音效时使用。
---

# Web Mini-Game · 纯前端网页小游戏手册

从 bird-diary「窗台」和 music-diary「跟谱弹琴」两个已上线作品中提炼。两份逐段拆解见 [references/case-windowsill.md](references/case-windowsill.md) 与 [references/case-keyboard-piano.md](references/case-keyboard-piano.md)。

## 0. 底线

- 纯 HTML/CSS/vanilla JS，零依赖、零构建，GitHub Pages 根目录直接托管。
- 游戏可以嵌在内容站点的一个 `<section>` 里，也可以独立成站；两种形态共享下面所有模式。

## 1. 架构：三层分离

```
engine（规则/状态） ←纯数据，绝不碰 DOM
   ↓ 提供状态与事件
ui（渲染/输入）     ←把状态画出来，把输入翻译成 engine 调用
   ↓ 委托表现细节
animations（表现）  ←动画、音效、粒子；可整体替换而不动玩法
```

- 嵌入式小游戏可以在一个 IIFE 里用注释分段实现这三层（窗台的做法）；独立站点拆成 `js/engine.js`、`js/ui.js`、`js/animations.js` 三个文件。
- **engine 必须可在 Node 里加载**（文件尾部 `if (typeof module !== "undefined") module.exports = …`），配 `node tests/engine.test.js` 跑规则测试。规则越复杂（如棋类）这条越重要。
- UI 状态集中放在一个 `state` 对象里（当前选中、动画锁、按住的键…），不要散在闭包各处。

## 2. 数据驱动：内容与机制都进配置表

把一切可枚举的东西做成顶层常量表，循环渲染，新增内容零逻辑改动：

- 窗台：`SCENES`（场景栖点坐标）、`SHOP_ITEMS`（商店道具及其效果字段）、`WS_RARITY`（稀有度→刷新权重/金币）。
- 弹琴：`NOTES`（音名/半音/键位）、`MELODIES`（曲谱字符串，`|` 分句、`+` 和弦）、`TIMBRES`（音色合成参数）。

要点：

- 配置项用**声明式效果字段**（`perches: 2`、`rate: true`、`payout: true`），由统一的结算函数解读，避免每个道具一段 if。
- 给内容设计一种**人能直接读写的微格式**（如曲谱 `"E5 D#5 E5 | A4+A3 …"`），加载时一次性解析成结构化 steps。
- 场景/关卡做成可替换的顶层配置（`SCENES.windowsill` → 以后可加 `SCENES.garden`），主循环不感知具体场景。

## 3. 嵌入式游戏：内容即资产

嵌在内容站点里的游戏，**直接复用站点真实数据**，让游戏成为内容的「活的延伸」：

- 窗台的刷鸟池来自图鉴的 `speciesMap`（拍到过的物种才会飞来，按真实稀有度加权），拍照后可跳回该物种的图鉴档案。
- 弹琴的每首曲谱带 `entryId` 链回日记条目，弹完可跳去看作品详情。

这条双向链接（游戏→档案、档案→游戏）是嵌入式游戏的灵魂，新作品必须保留。

## 4. 输入：键盘 + 鼠标 + 触屏

- 触屏：按钮用 `touchstart`（`{ passive: false }` + `preventDefault()` 防双击缩放/滚动）+ `touchend/touchcancel` 成对处理；或统一用 pointer events。场景容器加 `touch-action: manipulation; user-select: none`。
- 物理键盘：
  - `keydown` 里先排除 `e.repeat / metaKey / ctrlKey / altKey` 和输入框焦点（`isTypingTarget`）；
  - 用 `state.keysHeld[e.key] = …` 记录按下映射，`keyup` 按同一张表释放，保证 keydown/keyup 配对；
  - `window blur` 时释放所有按住的键（防止切走后音符卡住）。
- 鼠标按住语义：`mousedown` 触发、`mouseup`/`mouseleave` 释放。
- 命中判定可以用几何而非 DOM 事件（窗台拍照：快门时计算取景框中心到每只鸟的距离），这样视觉元素可以 `pointer-events: none`。

## 5. 经济系统与存档

- `localStorage` 持久化，键名带仓库前缀（`bd-ws-coins`）；读取时给默认值并做 `parseInt/JSON.parse` 容错。
- 集合用 `Set` + `JSON.stringify([...set])` 存取。
- **改存档结构必须写一次性迁移**（窗台的 `wsMigrateOwned`：检测新键不存在→读旧键→映射→写新键），永远不让老玩家丢进度。
- 数值设计套路：稀有度权重表（常见 100 → 极稀有 6）反向对应奖励（1 → 8 金币），「新物种首次奖励翻倍」制造收集动机；商店道具分 `place`（可重复购买、放置在场景里产生局部吸引）与 `upgrade`（一次性全局乘数）两类。
- 加权随机选取：`r = Math.random() * totalWeight` 然后逐项扣减——别用排序或重试。

## 6. 动画：CSS 为主，JS 只负责编排

- 常驻动画用 CSS `@keyframes`（待机浮动 `wsBob`、云飘 `wsDrift`），一次性动画用「加 class → `animationend`/`setTimeout` 后移除」的 pose 层（`wsHop`）。**把循环动画层和一次性动画层分成两个嵌套元素**，避免互相打架。
- 位移用 `transition: left/top` + 改样式触发；插入新元素后要 **双重 `requestAnimationFrame`** 再改目标值，否则过渡不生效（spawn 飞入就是这么做的）。
- 元素的锚点语义要明确：窗台的鸟用负 margin 把锚点定在「脚下」，放置物用 `translate(-50%, -100%)` 锚在底边中心——所有坐标都以「站立点」为准，混用会错位。
- 反馈三件套：飘字（`+2 🪙` 上浮淡出）、闪光（全屏白闪 0.4s）、toast（底部操作条）。都是「创建元素 → animation → 定时移除」。
- 动画时长 0.5–1s；只在动画期间短暂锁输入，不要让玩家等。
- `will-change` 只加在真正频繁变换的元素上。

## 7. 声音：Web Audio 合成，不带音频文件

完整配方见 [references/case-keyboard-piano.md](references/case-keyboard-piano.md)。要点：

- `AudioContext` 必须**懒初始化**在用户手势里，并处理 `state === "suspended"` 时 `resume()`。
- 一个 `buildVoice(ctx, freq, spec)` 通用合成器：partials（分音列表：波形/倍频/失谐/增益）+ 可选 lowpass filter + 可选 vibrato LFO + ADSR 包络；音色就是一张 `spec` 参数表，加新音色零代码。
- 按住延音、松开衰减：voice 返回 `{ stop }`；自衰减音色（钢琴）设 `maxSeconds` 兜底清理，防止泄漏节点。
- 频率：`f = 261.626 * 2^(semitone/12)`（C4 基准）。

## 8. 无障碍与响应式

- `prefers-reduced-motion: reduce` 下关掉所有装饰动画——**特别是全屏闪光**；位移类动画退化为透明度渐变；玩法必须完全不受影响。
- 交互元素一律真 `<button>` + `aria-label`/`aria-pressed`/`aria-expanded`；纯装饰元素 `aria-hidden="true"` 或 `pointer-events: none`。
- 移动端断点缩小场景高度和棋子/精灵尺寸；hover 才能看到的信息（如鸟名标签）包在 `@media (hover: hover)` 里，触屏给替代路径。
- 双语站点用 `data-i18n` 字典模式（沿用宿主站点的现成机制）。

## 9. 新游戏检查清单

开工前：
- [ ] 读完本文件 + 至少一份案例研究
- [ ] 确定形态：嵌入式（复用宿主数据、IIFE 分段）还是独立站点（三文件分层 + Node 测试）

完工前：
- [ ] engine 不碰 DOM；独立站点的规则测试 `node tests/*.test.js` 全绿
- [ ] 手机触屏可玩（无 hover 依赖、无双击缩放）
- [ ] `prefers-reduced-motion` 下可玩
- [ ] 存档键带前缀；如改过结构，迁移已写
- [ ] 登记到 Agent-Game README 作品表，并更新主站 `agents.json` 的 `works`
