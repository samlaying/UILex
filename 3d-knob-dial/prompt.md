# 立体旋钮效果 (3D Knob Dial)

## 核心目标
用纯 CSS 实现具有真实质感的立体旋钮控件，通过分层结构 + 内外阴影 + 背景渐变模拟物理纵深。

## 实现步骤

### 1. 结构先行（最重要）
从外到内分层：
1. **最外层透明圆环** — 仅用外阴影描绘轮廓，背景透明
2. **深色圆盘** — 表面光泽 + 纵深效果
3. **圆盘上的刻度线** — 带浅色边框的直线
4. **中间立体旋钮** — 三个圆叠加（外圈、中圈、顶部）
5. **指针/光圈层** — 凹陷圆点 + 模糊光圈 + 数字刻度

### 2. 外层透明圆环
```css
.outer-ring {
  background: transparent;
  box-shadow: 0 0 15px rgba(0, 0, 0, 0.3);
  border-radius: 50%;
}
```
- 只做轮廓，不填充颜色

### 3. 深色圆盘
- 用 `box-shadow` 的内阴影做纵深
- 背景用径向渐变（radial-gradient）模拟表面光泽：
  ```css
  background: radial-gradient(
    circle at 40% 35%,
    rgba(255, 255, 255, 0.1),
    transparent 60%
  );
  ```

### 4. 立体旋钮（三层圆叠加）
- **底层圆**：深色，内阴影模拟侧面厚度
- **中层圆**：中等色，内外阴影 + 渐变模拟柱体曲面
- **顶层圆**：浅色，渐变模拟受光面，微弱内阴影模拟凹面

### 5. 指针与光圈
- 圆点用内阴影做凹陷效果
- 光圈用 `box-shadow` 大模糊半径 + 低透明度
- 数字与光圈放在同一层（非底层圆盘上），方便控制旋转

### 6. 交互：input 伪类驱动旋转
```css
input:checked + .knob-layer {
  transform: rotate(var(--angle));
}
```
- 利用 `<input type="radio">` 的 `:checked` 伪类
- 配合兄弟选择器 `+` 或 `~` 控制同层元素
- 每个触发区对应一个角度变量

## 关键要点
- **先拆解结构再写 CSS**，看到效果的分层是第一步
- 旋钮的立体感来自三层圆的阴影差异，不是单一属性
- input + 兄弟选择器是纯 CSS 实现状态切换的关键技巧
- 数字刻度必须和指针在同一层，才能统一旋转

## 结构参考
```html
<div class="outer-ring">
  <div class="disc">
    <div class="tick-marks">...</div>
    <div class="knob-assembly">
      <input type="radio" name="knob" id="pos-1">
      <input type="radio" name="knob" id="pos-2">
      ...
      <div class="knob-outer">
        <div class="knob-mid">
          <div class="knob-top">
            <div class="indicator-dot"></div>
          </div>
        </div>
      </div>
      <div class="pointer-glow"></div>
      <div class="number-ring">...</div>
    </div>
  </div>
</div>
```

## 常见问题
- **不够立体**：检查三层圆的阴影差异是否足够明显
- **旋转不对**：确保指针和数字在同一层，且 input 在目标元素之前（兄弟选择器要求）
- **表面没有光泽**：添加径向渐变高光，位置偏左上
- **刻度线不明显**：使用浅色边框而非背景色
