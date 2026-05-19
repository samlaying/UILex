# 搜索框交互 (Search Box Interaction)

## 核心目标
实现 B 站同款搜索框效果：包含悬停展开、聚焦高亮、搜索按钮动效等完整的交互反馈链路。

## 实现步骤

### 1. HTML 结构
```html
<div class="search-wrapper">
  <input type="text" class="search-input" placeholder="搜索...">
  <button class="search-btn">
    <svg><!-- 搜索图标 --></svg>
  </button>
</div>
```

### 2. 默认状态（未悬停）
```css
.search-wrapper {
  display: flex;
  align-items: center;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
  transition: all 0.3s ease;
}

.search-input {
  width: 200px;
  padding: 8px 12px;
  border: none;
  outline: none;
  background: transparent;
  transition: width 0.3s ease;
}
```

### 3. 悬停效果
```css
.search-wrapper:hover {
  border-color: #primary-color;
  box-shadow: 0 0 0 2px rgba(primary, 0.1);
}
```

### 4. 聚焦效果
```css
.search-input:focus {
  width: 300px;  /* 展开宽度 */
}

.search-wrapper:has(.search-input:focus) {
  border-color: #primary-color;
  box-shadow: 0 0 0 3px rgba(primary, 0.15);
}
```
- 输入框聚焦时宽度展开
- 外框高亮 + 光环效果

### 5. 搜索按钮动效
```css
.search-btn {
  background: #primary-color;
  border: none;
  padding: 8px 16px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.search-btn:hover {
  background: darken(#primary-color, 10%);
  transform: scale(1.05);
}

.search-btn:active {
  transform: scale(0.95);
}
```

### 6. 全局参数
```css
:root {
  --search-width: 200px;
  --search-expanded: 300px;
  --search-radius: 8px;
  --search-transition: 0.3s ease;
  --search-primary: #00a1d6;  /* B站蓝 */
}
```

## 关键要点
- `transition` 放在默认状态而非 hover/focus，确保双向过渡
- `:has()` 选择器可以根据子元素状态控制父元素样式
- 宽度展开是最核心的交互，必须有平滑过渡
- 按钮的 hover/active 效果增强操作确认感

## 常见问题
- **展开不流畅**：检查 `width` 是否有 `transition`
- **聚焦光环不消失**：确保 `transition` 在默认状态定义
- **按钮和输入框不对齐**：使用 `flex` + `align-items: center`
- **移动端宽度溢出**：使用 `max-width: 100%` 限制
