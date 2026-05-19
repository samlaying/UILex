# 简约交互按钮 (Minimalist Interactive Button)

## 核心目标
在简约外观下隐藏丰富的交互细节：标签滑出、色相旋转、阴影加深、SVG 角弧线、回弹贝塞尔曲线，实现"本该如此"的自然感。

## 实现步骤

### 1. HTML 结构
```html
<button class="minimal-btn">
  <span class="label-top">Hover</span>
  <span class="label-bottom">Active</span>
  <span class="main-content">
    <span class="text">内容文字</span>
  </span>
  <svg class="corner corner-tl">...</svg>
  <svg class="corner corner-tr">...</svg>
  <svg class="corner corner-bl">...</svg>
  <svg class="corner corner-br">...</svg>
</button>
```

### 2. 悬停效果组合
- **标签滑出**：上方/下方文字标签 `translateY` 滑入
- **色相旋转**：`filter: hue-rotate()` 动态变色
- **整体放大**：`transform: scale(1.02-1.05)` 微放大
- **阴影加深**：`box-shadow` 从浅到深

### 3. SVG 角弧线阴影
- 4 个角的 SVG 使用两层 `drop-shadow`：
  ```css
  .corner {
    filter:
      drop-shadow(0 2px 4px rgba(0, 0, 0, 0.2))
      drop-shadow(0 0 8px rgba(0, 0, 0, 0.1));
  }
  ```
- `drop-shadow` 而非 `box-shadow`，因为 SVG 形状不规则

### 4. 变量控制
```css
.minimal-btn {
  --shadow-offset: 4px;
  --shadow-blur: 15px;
  --transition-speed: 0.3s;
  --bounce: cubic-bezier(0.34, 1.56, 0.64, 1);

  transition:
    transform var(--transition-speed) var(--bounce),
    box-shadow var(--transition-speed) ease;
}
```
- 用变量统一控制阴影偏移、模糊、过渡速度
- 修改一处即全局生效

### 5. 回弹贝塞尔曲线
```css
transition-timing-function: cubic-bezier(0.34, 1.56, 0.64, 1);
```
- 第二个值 > 1.0 产生回弹效果
- 这是整个按钮"灵动且自然"的关键

### 6. 按下效果
```css
.minimal-btn:active {
  transform: scale(0.97);
  box-shadow:
    0 2px 8px rgba(0, 0, 0, 0.2),
    0 0 0 1px rgba(255, 255, 255, 0.1);
  --shadow-offset: 2px;
  --shadow-blur: 8px;
}
```
- 缩小 + 阴影减少 = 物理按压感

## 关键要点
- **真正的简约从不是简陋**：正是因为处理好了看不见的细节
- 变量统一控制确保参数一致性
- 回弹贝塞尔曲线（值 > 1.0）是自然交互感的来源
- SVG 用 `drop-shadow`，不要用 `box-shadow`

## 常见问题
- **交互不够灵敏**：过渡时间太长，缩短到 0.2-0.3s
- **没有弹性感**：缺少回弹贝塞尔曲线，加上 `cubic-bezier(0.34, 1.56, 0.64, 1)`
- **SVG 阴影不贴合**：用了 `box-shadow` 改为 `filter: drop-shadow()`
- **悬停效果太多显得花哨**：减少同时变化的属性数量
