# 案例研究 · 窗台 The Windowsill（bird-diary）

> 源码位置：[moltpany/bird-diary](https://github.com/moltpany/bird-diary) `index.html` 内嵌（CSS 段 `/* ─── windowsill ─── */`、JS 段 `// ─── windowsill ───`）。
> 形态：嵌入内容站点的互动场景。玩法：拍到过的鸟按稀有度飞来窗台，进入拍照模式取景按快门赚金币，金币买道具改变生态。

## 玩法循环

```
图鉴里有照片的物种 → 加权随机飞来栖点 → 📷 取景拍照 → 金币（稀有度定价，新物种翻倍）
        ↑                                                      ↓
   拍照后 toast 可跳回该物种图鉴档案            🛒 商店买树/喂食器/水盆/长焦 → 改变刷新机制
```

## 值得复用的具体做法

### 1. 内容即游戏资产
刷鸟池 `wsBuildPool()` 直接由图鉴数据 `speciesMap` / `friendsMap` 构建——只有拍到过（有 thumb）的物种会出现，权重来自真实稀有度。松鼠/蝴蝶等「朋友」以低权重（8）作为彩蛋访客混入。物种若有 AI 立绘（`PORTRAITS`）优先用立绘，否则用照片圆形裁切——同一个精灵两种皮肤，靠一个 `has-portrait` class 切换样式。

### 2. 数值表
```js
const WS_RARITY = {
  common:    { weight: 100, coins: 1 },
  uncommon:  { weight: 45,  coins: 2 },
  rare:      { weight: 16,  coins: 4 },
  very_rare: { weight: 6,   coins: 8 },
  domestic:  { weight: 35,  coins: 1 },
};
```
权重与奖励反向。首拍新物种额外 `+2×coins`。长焦镜头升级 = 全局 `payoutMult 1.5`。加权抽取用「随机数逐项扣减」法（`wsPick`）。

### 3. 栖点系统（场景可换的关键）
场景 = 一组栖点坐标百分比。`SCENES.windowsill.base` 是默认窗台位；每个放置的商店道具通过 `wsItemPerches()` 贡献附加栖点并带 `draws: 'bird'|'friend'` 吸引标签（树的栖点抬高 `dy:-22` 在树冠，喂食器在低处）。落点选择 `wsPickPerch()`：82% 概率优先匹配吸引标签的空闲栖点。占用判定用距离（`Math.hypot`，y 轴 ×1.4 椭圆化）。换场景（花园/3D）只需换 `SCENES` 配置，主循环不动。

### 4. 商店两类道具 + 声明式效果
`kind:'place'`（可重复买，买→进入放置模式→点场景落位才扣钱）与 `kind:'upgrade'`（一次性全局）。效果全是声明式字段（`perches/capacity/rate/rarity/payout`），由 `wsRecompute()` 一处统一结算出 `maxBirds/spawnBoost/rareBoost/payoutMult`。

### 5. 放置模式（ghost 交互）
买放置物后：幽灵图标跟随 `pointermove`，顶部出现说明条 + 取消按钮，`pointerdown` 落位（坐标 clamp 在可视区），Escape 取消。相机模式与放置模式互斥（`wsSetCamera(false)`）。

### 6. 拍照判定不走 DOM 事件
快门时几何判定：取景框矩形内、中心距最近的可拍鸟（`wsShutter`）。鸟元素层叠在取景框之下也无妨，因为判定与事件无关。空框是 miss，给一个灰色飘字反馈。

### 7. 动画分层
- 常驻层 `.ws-body`：`wsBob` 待机浮动循环。
- 一次性层 `.ws-pose`：`hop` class，重放靠 `remove → void el.offsetWidth → add` 强制 reflow。
- 位移用 `transition: left/top`；新鸟 spawn 先带 `spawning`（透明）插入到栖点上方 12%，**双重 requestAnimationFrame** 后移除 class 并下移到栖点，触发飞入过渡，480ms 后做落地小跳。
- 离场 `leaving` class：上飘 + 缩小 + 淡出，520ms 后移除 DOM。
- 反馈：飘字 `wsFloat`（1.1s 上浮淡出）、全屏白闪 `wsFlashFire`、底部 toast（带「查看」按钮跳图鉴，4.2s 自动消失，新 toast 顶掉旧的）。

### 8. 环境节拍器
`setInterval(wsTick, 1600)`：`document.hidden` 时跳过；4% 概率随机一只自然离场；不足 `maxBirds` 时按概率补刷（喂食器把 0.5 提到 0.82）。场景因此「活着」而不是静态摆设。

### 9. 存档与迁移
键：`bd-ws-coins / bd-ws-placed / bd-ws-upgrades / bd-ws-photographed`。`wsMigrateOwned()` 把旧的单一 owned 数组迁移成放置实例 + 升级集合：检测新键不存在才执行，旧 id 映射（`shrub→tree`），给老物品分配预设坐标。

### 10. 无障碍
`prefers-reduced-motion: reduce` 下：关闭 bob/hop/云/toast 动画，**特别是全屏快门闪光**；飘字不再上浮淡出而是停留到 JS 移除。锚点约定：鸟用负 margin 锚在脚下，装饰物用 `translate(-50%,-100%)` 锚在底边中心，所有坐标语义统一为「站立点」。
