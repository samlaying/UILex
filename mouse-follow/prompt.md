# 鼠标跟随效果 (Mouse Follow Effect)

## 核心目标
用纯 CSS 实现鼠标跟随效果，通过网格触发区 + 兄弟选择器高效控制元素响应。

## 实现步骤

### 1. 网格触发区铺设
- 在目标元素上方铺一层等大的网格
- 每个网格单元是一个触发区：
  ```html
  <div class="grid-trigger" style="--col: 1; --row: 1"></div>
  <div class="grid-trigger" style="--col: 2; --row: 1"></div>
  ...
  <div class="target-element">内容</div>
  ```

### 2. 兄弟选择器联动
- 触发区和目标元素在同一层级
- 使用 `~` 或 `+` 兄弟选择器：
  ```css
  .grid-trigger:hover ~ .target-element {
    transform: translate(var(--offset-x), var(--offset-y));
  }
  ```

### 3. 偏移量计算
- 根据网格位置设置 CSS 变量：
  ```css
  .grid-trigger[style*="--col: 1"] { --offset-x: -10px; }
  .grid-trigger[style*="--col: 2"] { --offset-x: 0px; }
  .grid-trigger[style*="--col: 3"] { --offset-x: 10px; }
  ```
- 或用 JS 动态计算偏移

### 4. 支持的变换类型
- **偏移**：`translate(x, y)` — 位移跟随
- **旋转**：`rotate(deg)` — 倾斜跟随
- **缩放**：`scale(n)` — 放大/缩小
- 可以组合使用

### 5. 过渡效果
```css
.target-element {
  transition: transform 0.3s ease-out;
}
```
- 过渡时间 0.2-0.4s 产生自然跟随感
- `ease-out` 让运动有减速感

## 关键要点
- **不要想太复杂**：核心就是网格触发区 + 兄弟选择器
- 触发区用绝对定位覆盖在目标区域上方
- 触发区本身透明不可见（`opacity: 0; pointer-events: auto`）
- 网格越密，跟随越精细（但 HTML 元素更多）

## 关键参数参考
```css
.trigger-area {
  position: absolute;
  top: 0; left: 0;
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  grid-template-rows: repeat(5, 1fr);
  width: 100%; height: 100%;
  z-index: 10;
}

.trigger-area > div {
  opacity: 0;
}

.trigger-area > div:hover ~ .target {
  transition: transform 0.3s ease-out;
}

/* 每个触发区控制不同偏移 */
```

## 常见问题
- **跟随不流畅**：网格太稀疏，增加列数和行数
- **目标元素被遮挡**：触发区设为 `pointer-events: auto` 但 `opacity: 0`
- **偏移方向反了**：检查偏移量的正负值
- **想要更精细的控制**：需要 JS 监听 `mousemove` 事件
