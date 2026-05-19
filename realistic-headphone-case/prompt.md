# 真实质感耳机盒 (Realistic Headphone Case)

## 核心目标
用极简结构（仅两个形状 + 60 余行代码）还原真实耳机盒的厚重质感。核心思想：**结构合理性优于代码堆砌**。

## 实现步骤

### 1. 极简结构分析
整个耳机盒只需要两个形状：
- **形状 1**：圆角矩形 — 盒子整体背景
- **形状 2**：细矩形 — 中间缝隙

### 2. 盒子主体（形状 1）
- 圆角矩形作为整体容器
- 核心质感通过多层 `box-shadow` 堆叠实现：
  ```css
  .case {
    width: 180px;
    height: 160px;
    border-radius: 30px;
    background: #f5f5f7;
    box-shadow:
      /* 外部投影 - 悬浮感 */
      0 20px 60px rgba(0, 0, 0, 0.3),
      0 10px 20px rgba(0, 0, 0, 0.15),
      /* 底部边缘 - 厚度 */
      0 2px 0 rgba(0, 0, 0, 0.05),
      /* 内部深度 - 凹陷感 */
      inset 0 2px 4px rgba(255, 255, 255, 0.8),
      inset 0 -2px 4px rgba(0, 0, 0, 0.1),
      /* 表面光泽 */
      inset 0 0 30px rgba(255, 255, 255, 0.1);
  }
  ```
- **多层阴影构建厚重感**，而非复杂的 HTML 结构

### 3. 中间凹槽
- 用线性渐变实现，不是额外的 DOM 元素：
  ```css
  background: linear-gradient(
    to bottom,
    transparent 45%,
    rgba(0, 0, 0, 0.08) 47%,
    rgba(0, 0, 0, 0.12) 50%,
    rgba(0, 0, 0, 0.08) 53%,
    transparent 55%
  );
  ```

### 4. 缝隙（形状 2）
- 一个矩形 + 伪元素：
  ```css
  .gap {
    width: 60%;
    height: 2px;
    background: rgba(0, 0, 0, 0.15);
    position: absolute;
    top: 50%;
    left: 20%;
  }

  .gap::before, .gap::after {
    content: '';
    position: absolute;
    width: 8px;
    height: 8px;
    background: rgba(0, 0, 0, 0.06);
    border-radius: 50%;
  }
  ```

### 5. 指示灯与文字
- 指示灯：小圆点 + 绿色发光阴影
- 文字：浅色小字，绝对定位

## 关键要点
- **比图片更清晰，比 SVG 更容易控制**
- 实现一种效果的方法有很多，找到最合适的结构本身就是一种优化
- 不要用 DOM 元素去实现可以用 CSS 属性（渐变、阴影）实现的效果
- **结构先行，参数调优是最后一步**

## 常见问题
- **不够真实**：阴影层数不够，增加不同模糊半径的阴影层
- **盒子太扁/太厚**：调整 `border-radius` 和尺寸比例
- **凹槽不自然**：线性渐变的过渡区域不够平滑，加宽中间渐变区
- **像画出来而非渲染**：缺少光泽层，添加 `inset` 高光阴影
