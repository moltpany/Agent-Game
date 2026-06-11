# 案例研究 · 跟谱弹琴 Follow-the-Score Piano（music-diary）

> 源码位置：[moltpany/music-diary](https://github.com/moltpany/music-diary) `keyboard-game.js`（独立文件，IIFE）。
> 形态：嵌入内容站点的音乐小游戏。玩法：屏幕钢琴 + 实体键盘，按简谱逐音弹奏日记里收藏的曲目，五种合成音色，支持双手和弦与八度移位。

## 玩法循环

```
日记收藏的作品（entryId） → 转成 C 调简谱 → 高亮下一步 → 按对推进 / 按错闪红
                                                  ↓
                              弹完整曲 🎉 终止式 flourish → 链接跳回作品详情
```

## 值得复用的具体做法

### 1. 曲谱微格式
一首曲子就是一个字符串：`"E5 D#5 E5 B4 | A4+A3 C4 E4 A4"`——空格分音、`|` 分句（渲染为小节线、不占步数）、`+` 连接同一步的双手和弦（旋律+低音）。加载时一次性解析为 `steps: string[][]`。新增曲目 = 加一个对象，零逻辑改动。每首带 `group`（下拉框 optgroup 分组）、`short`、`entryId`（链回日记条目）。来源核对说明直接写在每首的注释里（至少两个独立记谱来源吻合才收录）——内容可信度也是游戏品质的一部分。

### 2. 键位布局
仿主流 virtual-piano：左手 C3–B3 在底排字母（黑键在 home row），右手 C4–F5 在 QWERTY 排（黑键在数字排）。`NOTES` 表一处定义 `name/semitone/black/key`，由它派生 `NOTE_BY_NAME` 与 `KEY_TO_NOTE` 两张索引。频率 `261.626 * 2^(semitone/12)`。

### 3. 通用合成器 buildVoice
`buildVoice(ctx, freq, spec)`：
- `spec.partials`：分音列表 `{ type, ratio, detune, gain }` 各起一个 oscillator；
- 可选 `spec.filter(freq)` 低通；可选 `spec.vibrato { rate, depth }` —— 一个 LFO 通过 gain 节点调制所有 oscillator 的频率；
- 包络：`attack` 线性到 `peak`，可选 `decayTo/decay` 指数衰减；
- 返回 `{ stop }`：松键时 `cancelScheduledValues → 指数衰减 release → osc.stop()`；
- 自衰减音色（钢琴/八音盒）设 `maxSeconds` 定时兜底 kill，防节点泄漏。

五种音色（钢琴/八音盒/弦乐/长笛/管风琴）只是五张 `spec` 参数表：钢琴 = 双 triangle 微失谐 + 二倍频 sine + 低通快衰减；弦乐 = 三 sawtooth 失谐齐奏 + 颤音 + 慢起音；管风琴 = 1/2/3/4 倍频 sine 加法合成。**加新音色零代码**。

### 4. AudioContext 纪律
懒初始化（首个音符才 `new AudioContext`），每次使用前检查 `state === "suspended"` 则 `resume()`（移动端自动暂停策略）。总线上挂一个 master gain (0.4)。

### 5. 输入配对
- 物理键盘：`keydown` 排除 `repeat/meta/ctrl/alt` 与输入框焦点；`state.keysHeld[e.key] = noteName` 记录映射，`keyup` 按表释放；`window blur` 释放全部（防切走卡音）。`-/=` 全键盘八度移位（free play 保留，选谱时重置为原位以免和印在键帽上的字母矛盾）。
- 屏幕琴键：`mousedown/mouseup/mouseleave` + `touchstart({passive:false})/touchend/touchcancel` 成对绑定，down/up 分别对应发声与止音。

### 6. 推进逻辑（含和弦）
游戏监听**实际发声音高**（八度移位后的），所以移位键盘也必须弹出谱面写的音才能推进。当前步是数组：按对一个音记入 `state.got`，集齐才 `pos+1`（双手音可先后按下）；缺音时状态栏提示还差哪个键。按错：当前音符闪红 220ms（加 class → setTimeout 移除）。弹完：状态栏庆祝 + `playFlourish()` 琶音终止式（C-E-G-C 依次定时发声）。

### 7. 简谱渲染
音名 → 简谱数字（C=1…B=7），高八度上加点、低八度下加点、♯ 前缀，数字正下方印对应键帽字母——**谱面即教学**。当前步高亮、已弹变灰、和弦步竖排（旋律上低音下）。`scrollIntoView({block:'nearest'})` 跟随进度。

### 8. 与日记互链
每首谱下方渲染「这段旋律来自日记里收藏的作品 → 查看详情」，调用宿主暴露的 `window.musicDiarySelectEntry(entryId, …)`；游戏与内容互为入口。

### 9. 移植提示
`buildVoice` + `TIMBRES` 是一套可整体搬走的零依赖合成器；曲谱微格式适用于一切「按序列输入推进」的玩法（节奏、出招表、口令）。
