# 视差 Banner 效果 (Parallax Banner)

## 核心目标
实现原理清晰、手感自然、具备生产可用性的视差 Banner。多层素材叠加，近层快远层慢，配合 lerp 缓动产生惯性重量感。

## 实现步骤

### 1. 画面分层（HTML 结构）
- 最外层 `.hero-banner` 作为效果容器
- 子元素为不同图层，每层用绝对定位叠在一起
- 公共 `.layer` 类设置 `inset: -10%`，为位移留出余量，避免露出背景
- 容器设 `overflow: hidden` 裁切超出部分

### 2. 坐标归一化（输入标准化）
链路：`clientX/Y` → 相对容器坐标 → 以中心为原点 → 标准化 [-1, 1]

- `localX = clientX - rect.left`（指针相对容器左上角）
- `centerX = localX - rect.width / 2`（以容器中心为原点，带正负方向）
- `normalizedX = centerX / (rect.width / 2)` → 固定 [-1, 1] 区间
- 标准化后参数语义清晰：不再混入容器尺寸

### 3. 图层配置抽象
每层配置三个值：元素本身、X 方向最大偏移(px)、Y 方向最大偏移(px)
```js
const layers = [
  { el: bgEl,     maxDX: 6,   maxDY: 4 },   // 最远 — 移动最少
  { el: midEl,    maxDX: 18,  maxDY: 12 },
  { el: titleEl,  maxDX: 30,  maxDY: 20 },
  { el: fgEl,     maxDX: 48,  maxDY: 32 },   // 最近 — 移动最多
];
```
- 位移量 = `normalizedInput × maxD`，语义明确：就是该层的最大像素偏移

### 4. Lerp 线性插值（平滑手感）
- 不直接设置目标位置，维护 `currentPos` 和 `targetPos`
- 每帧：`current += (target - current) × 0.1`
- 差值越来越小 → 移动越来越慢 → 惯性重量感
- 指针停下后图层还会轻轻滑一段再停住

### 5. 渲染循环启停控制
- `isRunning` 标志防止重复 `requestAnimationFrame`
- 启动：`pointermove` 时调用 `startRender()`
- 停止：当所有层的 `current - target < 0.01`（阈值）时，对齐并终止
- 不要用 `===` 判断，lerp 逐步逼近永远不会精确相等

### 6. 复位机制
- `pointerleave` → `target = { x: 0, y: 0 }` + `startRender()`
- Banner 自动回航到初始平衡状态

### 7. 生产优化（进阶）
- **无障碍降级**：`prefers-reduced-motion` 或触屏设备退化为静态
- **时间驱动**：将插值步进与 `deltaTime` 挂钩，而非帧率
  ```js
  const factor = 1 - Math.pow(1 - 0.1, deltaTime / 16.67);
  ```

## 关键要点
- 先标准化输入 → 配置只关心"偏移多少像素"
- 配置与逻辑分离：遍历配置数组，统一渲染
- 渲染循环：事件只更新目标，raf 只更新位置
- 启停控制：状态标志 + 阈值判断 + 复位回原点
