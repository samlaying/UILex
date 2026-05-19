# 嵌套圆环律动 (Nested Ring Rhythm)

## 核心目标
用统一动画 + 逐层延迟实现嵌套圆环的呼吸律动效果，仅用一个动画定义。

## 实现步骤

### 1. 统一动画定义
所有圆环共享同一个 `@keyframes`：
```css
@keyframes breathe {
  0%, 100% {
    transform: scale(1);
    opacity: 0.6;
    box-shadow: 0 0 20px rgba(color, 0.3);
  }
  50% {
    transform: scale(1.1);
    opacity: 1;
    box-shadow: 0 0 40px rgba(color, 0.6);
  }
}
```

### 2. 延迟产生律动（核心）
- 每层圆环设置不同的 `animation-delay`
- 使用 CSS 变量控制：
  ```css
  .ring {
    animation: breathe 3s ease-in-out infinite;
    animation-delay: calc(var(--ring-index) * 0.3s);
  }
  ```
- 延迟间隔 0.2-0.5s 产生波浪式扩散效果
- **时间差才是律动的灵魂**

### 3. 层级结构
```html
<div class="ring" style="--ring-index: 0"></div>
<div class="ring" style="--ring-index: 1"></div>
<div class="ring" style="--ring-index: 2"></div>
<div class="ring" style="--ring-index: 3"></div>
```
- 用绝对定位让所有圆环中心对齐
- 外层圆环 > 内层，通过 `width`/`height` 控制

### 4. 颜色与透明度
- 每层可用同一色系的渐变透明度
- 外层透明度更低，内层更高
- 或者统一颜色，靠 scale 动画本身产生层次

### 5. 动画时间函数
- `ease-in-out` 产生自然的呼吸感
- 或 `cubic-bezier(0.45, 0, 0.55, 1)` 更平滑
- 避免使用 `linear`，会失去有机感

## 关键要点
- **一个变量控制延迟**：`animation-delay: calc(var(--ring-index) * Xs)`
- 不需要为每层写不同的动画，只需不同的延迟
- `transition` 不适合此场景，因为它不能主动触发
- `animation` 配合 `infinite` 才能持续循环

## 关键参数参考
```css
.ring {
  position: absolute;
  border-radius: 50%;
  border: 2px solid rgba(100, 200, 255, 0.4);
  animation: breathe 3s cubic-bezier(0.45, 0, 0.55, 1) infinite;
  animation-delay: calc(var(--ring-index) * 0.35s);
}

.ring:nth-child(1) { width: 100px; height: 100px; }
.ring:nth-child(2) { width: 150px; height: 150px; }
.ring:nth-child(3) { width: 200px; height: 200px; }
```

## 常见问题
- **没有律动感**：延迟间隔太小或为 0，增大到 0.3s 以上
- **看起来混乱**：动画周期太短或延迟间隔太大，保持周期:间隔 ≈ 8:1 到 10:1
- **呼吸感不自然**：时间函数用了 `linear`，换成 `ease-in-out`
- **圆环不够清晰**：增加 `border` 宽度或添加微弱 `box-shadow`
