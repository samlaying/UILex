# 布局问题 vs 定位问题 (Layout vs Position)

## 核心目标
区分"布局问题"和"定位问题"的本质差异，掌握何时用 CSS Grid（保留文档流）实现视觉重叠，何时才该用 absolute 定位。

## 判断方法

> **关键问题：这个元素需不需要参与父容器的尺寸计算？**

- 内容一变，父容器应跟着重新计算尺寸 → **布局问题** → CSS Grid
- 主要关心相对于锚点/鼠标/视口的位置 → **定位问题** → position: absolute

## 场景：海报文案重叠

### 错误做法：滥用绝对定位
```css
.poster { position: relative; height: 400px; /* 固定值，易溢出 */ }
.poster-bg    { position: absolute; /* 脱离文档流 */ }
.poster-text  { position: absolute; bottom: 0; /* 父容器感知不到 */ }
```

**问题链**：
1. 子元素全部 absolute → 脱离文档流
2. 父容器高度坍缩为 0 → 被迫手写固定 height
3. 固定 height 只对当前文案+当前宽度有效
4. 宽度变或文案长 → 溢出 → 反复补媒体查询

### 正确做法：CSS Grid
```css
.poster {
  display: grid;
  min-height: 600px; /* 设计下限保障，非固定值 */
}
.poster-bg   { grid-area: 1 / 1; }
.poster-text { grid-area: 1 / 1; align-self: end; }
```

**原理**：
- `grid-area: 1 / 1` 让两个元素占同一网格单元 → 视觉重叠
- 仍是正常 grid item → 参与容器尺寸计算
- 内容自然撑开容器，不需要猜高度
- `min-height` 保证设计下限，内容超限时自动变高

### 对比

| 对比项 | 绝对定位 | CSS Grid |
|--------|---------|---------|
| 高度 | 手动固定，易溢出 | 内容自适应撑开 |
| 文案变化 | 反复调 height/媒体查询 | 自动适应 |
| 响应式 | 脆弱，大量补丁 | 健壮，天然响应式 |
| 文档流 | 脱离 | 保留 |

## 常见问题
- **什么情况才该用 absolute？** → tooltip、dropdown、鼠标跟随等"坐标驱动位置"的场景
- **Grid 重叠后怎么控制层级？** → `z-index` 正常工作，不需要 absolute
- **min-height 和 height 怎么选？** → 需要内容自适应用 `min-height`，需要精确固定用 `height`
