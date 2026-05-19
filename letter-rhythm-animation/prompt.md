# 字母律动动画 (Letter Rhythm Animation)

## 核心目标
将文字拆分为独立字母元素，通过差异化的动画参数产生有节奏的视觉律动效果。

## 实现步骤

### 1. 字母拆分
- 每个字母包裹为独立 `<span>` 元素
- 可手动拆分或用 JS 自动拆分文本
```html
<span class="letter" style="--i: 0">H</span>
<span class="letter" style="--i: 1">E</span>
<span class="letter" style="--i: 2">L</span>
...
```

### 2. 动画属性组合
每个字母的动画同时控制多个属性：
- **透明度**：`opacity` 0 → 1 → 1，产生出现/消失感
- **模糊**：`filter: blur()` 2-4px → 0，产生聚焦感
- **阴影**：`text-shadow` 或 `box-shadow` 从无到有，增加深度
- **缩放**：`transform: scale()` 0.5-0.8 → 1，产生弹出感
- **位移**：`transform: translateY()` 10-20px → 0，产生浮动感

### 3. 延迟时间产生节奏
- 使用 CSS 自定义属性控制延迟：
  ```css
  .letter {
    animation-delay: calc(var(--i) * 0.08s);
  }
  ```
- 延迟间隔 0.05-0.12s 之间效果最好
- 间隔太短看不出节奏，太长失去连贯性

### 4. 时间函数选择
- 推荐使用贝塞尔曲线带回弹：
  ```css
  animation-timing-function: cubic-bezier(0.34, 1.56, 0.64, 1);
  ```
- 回弹效果让动画更有弹性
- `ease-out` 是最简单的替代方案

### 5. 星点/装饰元素
- 同样的思路：独立元素 + 不同的位置/大小/动画延迟
- 随机感来源于参数的差异化，不是真正的随机
- 闪烁效果用 `opacity` 1 → 0 → 1 配合不同延迟

## 关键参数参考
```css
@keyframes letter-rhythm {
  0% {
    opacity: 0;
    filter: blur(4px);
    transform: translateY(15px) scale(0.8);
    text-shadow: 0 0 0 transparent;
  }
  50% {
    opacity: 1;
    filter: blur(0);
    text-shadow: 0 0 20px rgba(255, 255, 255, 0.5);
  }
  100% {
    opacity: 1;
    filter: blur(0);
    transform: translateY(0) scale(1);
    text-shadow: 0 0 10px rgba(255, 255, 255, 0.3);
  }
}

.letter {
  display: inline-block;
  animation: letter-rhythm 1.2s ease-out forwards;
  animation-delay: calc(var(--i) * 0.08s);
}
```

## 常见问题
- **没有节奏感**：延迟间隔太一致或太短，调整 `calc(var(--i) * Xs)` 的系数
- **动画太生硬**：缺少模糊或缩放的过渡，加上 `filter: blur()` 和 `scale()`
- **看起来像故障而非设计**：减小位移和模糊的幅度，降低戏剧性
- **回弹太夸张**：贝塞尔曲线第二个值降低到 1.2-1.3
