# 飞机起飞按钮动画 (Plane Button Animation)

## 核心目标
实现按钮点击时的飞机起飞动画效果，通过两阶段动画 + 精确时序控制完成复杂的交互反馈。

## 实现步骤

### 1. 动画分两阶段

**第一阶段：图标切换**
- 图标 1 旋转同时位移离开
- 图标 2 从透明度 0 渐显到位
- 按钮向下抖动一次（`translateY` 微移 + 回弹）
- 整体向上位移

**第二阶段：文字切换**
- 旧文字消失（`opacity: 0`, `translateY` 上移）
- 新文字出现（`opacity: 1`, `translateY` 下移到位）
- 图标向左移，文字出现，动画完成

### 2. 时序控制
```css
/* 第一阶段 */
.icon-switch { animation-delay: 0s; }
.button-bounce { animation-delay: 0.15s; }
.button-rise { animation-delay: 0.3s; }

/* 第二阶段 */
.old-text-fade { animation-delay: 0.4s; }
.new-text-appear { animation-delay: 0.5s; }
.icon-shift { animation-delay: 0.5s; }
```
- 每个动作之间有明确的先后顺序
- 延迟时间间隔 0.1-0.15s 产生流畅的连续感

### 3. 动画定义
```css
@keyframes icon-rotate-out {
  0% { transform: rotate(0deg) translateX(0); opacity: 1; }
  100% { transform: rotate(-30deg) translateX(-10px); opacity: 0; }
}

@keyframes icon-rotate-in {
  0% { transform: rotate(30deg) translateX(10px); opacity: 0; }
  100% { transform: rotate(0deg) translateX(0); opacity: 1; }
}

@keyframes bounce-down {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(4px); }
}

@keyframes text-swap {
  0% { opacity: 1; transform: translateY(0); }
  100% { opacity: 0; transform: translateY(-10px); }
}
```

### 4. 结构排布
```html
<button class="plane-btn">
  <span class="icon icon-old">✈️</span>
  <span class="icon icon-new">🛫</span>
  <span class="text text-old">发送</span>
  <span class="text text-new">已发送</span>
</button>
```

## 关键要点
- **理清布局，定好时序**，剩下就是对每一帧的掌控
- 复杂动画的本质是多个简单动画的精确编排
- 使用 `animation-fill-mode: forwards` 保持动画结束状态
- `forwards` + 精确的 `delay` = 无缝衔接

## 常见问题
- **动画不连贯**：延迟时间设置不合理，调整各阶段的 delay
- **看起来卡顿**：元素在动画结束状态跳回初始状态，需要 `forwards`
- **图标/文字重叠**：绝对定位 + `opacity` 控制可见性，不要用 `display`
- **时序混乱**：画出时间线，标注每个动画的 start 和 duration
