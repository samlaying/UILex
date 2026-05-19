# 分屏图片对比 (Image Compare Slider)

## 核心目标
使用 `image-compare-viewer` 库实现轻量的分屏图片对比滑块效果。

## 实现步骤

### 1. 引入资源
```html
<link rel="stylesheet" href="https://unpkg.com/image-compare-viewer/dist/image-compare-viewer.min.css">
<script src="https://unpkg.com/image-compare-viewer/dist/image-compare-viewer.min.js"></script>
```

### 2. HTML 结构
```html
<div id="image-compare">
  <img src="after.jpg" alt="After">
  <img src="before.jpg" alt="Before">
</div>
```
- 注意顺序：第一张图是底层（after），第二张图是滑块覆盖层（before）

### 3. JS 初始化
```javascript
const viewer = new ImageCompare(document.getElementById('image-compare'), options).mount();
```

### 4. 常用自定义参数
```javascript
const options = {
  controlColor: "#ffffff",      // 滑块颜色
  controlShadow: true,          // 滑块阴影
  addCircle: true,              // 圆圈手柄
  smoothing: true,              // 平滑过渡
  hoverStart: true,             // 鼠标移入开始
  verticalMode: false,          // 垂直模式
  startingPosition: 50,         // 初始位置百分比
  fluidMode: false,             // 流式布局
  showLabels: true,             // 显示标签
  labelOptions: {
    before: 'Before',
    after: 'After',
    onHover: true               // 鼠标悬停时显示
  }
};
```

### 5. 关键参数说明
- `addCircle`：添加圆形拖拽手柄，推荐开启
- `startingPosition`：0-100，初始分割位置
- `verticalMode`：切换为上下对比
- `smoothing`：开启后拖动更顺滑

## 关键要点
- 这是一个轻量级专用库，比自己实现更稳定
- 两张图片尺寸必须一致
- 初始化只需一行代码，自定义通过 options 对象
- 适合产品对比、修图前后、设计迭代等场景

## 常见问题
- **图片不对齐**：确保两张图尺寸完全一致
- **滑块不显示**：检查 CSS 和 JS 资源是否加载成功
- **拖动不流畅**：开启 `smoothing: true`
- **移动端不支持**：该库支持触摸事件，检查是否被其他元素遮挡
