# 水滴变形效果 (Water Droplet)

## 核心目标
用纯 CSS 创建边缘不规则、有真实光影的水滴形状，并支持动态变形动画。

## 实现步骤

### 1. 不规则边缘（八参数圆角）
- 使用 `border-radius` 的八个值来创建有机形状：
  ```css
  border-radius: 50% 50% 50% 50% / 60% 40% 60% 40%;
  ```
- 四个水平半径 + 四个垂直半径，值不相等即产生不规则边缘
- 调整比例控制形状的"水滴感"程度

### 2. 双层内阴影 + 外阴影
- **深色内阴影**：模拟水滴内部阴影/折射暗面
  ```css
  inset 0 4px 10px rgba(0, 0, 0, 0.3)
  ```
- **浅色内阴影**：模拟水滴内部高光面
  ```css
  inset 0 -4px 8px rgba(255, 255, 255, 0.4)
  ```
- **外阴影**：模拟水滴在表面上的投影
  ```css
  0 8px 20px rgba(0, 0, 0, 0.2)
  ```
- 阴影颜色必须根据背景色调整，不能盲目套用

### 3. 高光创建
- 用伪元素（`::before`、`::after`）创建高光形状
- 高光形状也用不对称 `border-radius`
- **绝对定位在阴影的深色部分**（对侧），模拟光源反射
- 透明度 0.4-0.7，配合 `filter: blur(1-3px)` 让高光自然

### 4. 动态变形（可选）
- 直接改变 `width` 和 `height` 实现形变
- 加上 `filter: blur()` 在变形时增加模糊
- 用 `transition` 或 `@keyframes` 控制节奏
- 变形过程中圆角值也需要配合调整

## 关键参数参考
```css
.droplet {
  width: 80px;
  height: 100px;
  background: rgba(100, 180, 255, 0.6);
  border-radius: 50% 50% 50% 50% / 60% 40% 60% 40%;
  box-shadow:
    inset 0 4px 10px rgba(0, 0, 0, 0.25),
    inset 0 -4px 8px rgba(255, 255, 255, 0.35),
    0 8px 20px rgba(0, 0, 0, 0.15);
  position: relative;
  transition: all 0.6s ease;
}

.droplet::before {
  content: '';
  position: absolute;
  top: 15%;
  left: 20%;
  width: 30%;
  height: 25%;
  background: rgba(255, 255, 255, 0.5);
  border-radius: 50% 50% 50% 50% / 60% 40% 60% 40%;
  filter: blur(2px);
}
```

## 常见问题
- **形状太规则不像水滴**：调整圆角参数，让垂直和水平半径差异更大
- **没有体积感**：检查双层内阴影是否都有，且深浅对比够
- **高光位置不对**：高光应在光源方向的对侧（深色阴影区域上方）
- **变形不自然**：圆角值需要随宽高变化同步调整
