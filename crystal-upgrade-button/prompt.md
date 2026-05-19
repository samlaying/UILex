# 晶体升级按钮 (Crystal Upgrade Button)

## 核心目标
通过渐变、滤镜、毛玻璃、阴影光斑的组合实现具有晶体折射感的升级按钮，不到 200 行 CSS 即可完成。

## 实现步骤

### 1. 背景与色彩延伸
- 用线性渐变作为按钮背景，让色彩自然延伸到边缘：
  ```css
  background: linear-gradient(135deg, #ff0066, #9900ff, #00ccff);
  ```
- 配合 `background-clip` 确保渐变覆盖完整区域
- 色彩选择要饱和度高，为后续色相旋转做准备

### 2. 晶体边框
- 添加半透明边框模拟晶体切面：
  ```css
  border: 2px solid rgba(255, 255, 255, 0.2);
  border-top-color: rgba(255, 255, 255, 0.4);
  border-left-color: rgba(255, 255, 255, 0.3);
  ```
- 不同面不同透明度模拟光照差异

### 3. 色相旋转滤镜（悬停效果）
```css
.button:hover {
  filter: hue-rotate(90deg);
  transition: filter 0.5s ease;
}
```
- `hue-rotate` 实现鼠标悬停时颜色快速变换
- 配合 `transition` 让变换平滑

### 4. 毛玻璃叠加（两层）
- 两层毛玻璃效果叠加：
  ```css
  backdrop-filter: blur(8px) saturate(1.5);
  background: rgba(255, 255, 255, 0.05);
  ```

### 5. 折叠棱角感（三个滤镜配合内阴影）
- 关键组合：`blur` + `contrast` + `brightness` + 内阴影
  ```css
  filter: blur(0.5px) contrast(1.2) brightness(1.1);
  box-shadow: inset 0 1px 2px rgba(255, 255, 255, 0.3);
  ```
- 微弱的 blur + 增强对比度 = 棱角分明的折痕感

### 6. 光斑（14 个由渐变和阴影构成）
- 每个光斑是一个小的径向渐变或 box-shadow：
  ```css
  box-shadow:
    5px 3px 8px rgba(255, 200, 100, 0.3),
    -3px 5px 6px rgba(100, 200, 255, 0.2),
    ...;
  ```
- 即使去掉背景色，光斑轮廓也应清晰可见
- 光斑的位置需要模拟真实晶体折射的分布

## 关键要点
- 背景渐变 → 边框 → 色相旋转 → 毛玻璃 → 棱角滤镜 → 光斑，六步层层叠加
- 光斑是最后的灵魂层，由光影组成的轮廓本身就是好看的设计
- 好看不一定需要黑科技，基础结构的堆叠就是细节的全部

## 关键参数参考
```css
.crystal-button {
  background: linear-gradient(135deg, #ff0066, #9900ff, #00ccff);
  border: 2px solid rgba(255, 255, 255, 0.25);
  border-radius: 12px;
  backdrop-filter: blur(8px);
  filter: contrast(1.1);
  box-shadow:
    /* 内部光泽 */
    inset 0 1px 2px rgba(255, 255, 255, 0.3),
    inset 0 -1px 2px rgba(0, 0, 0, 0.2),
    /* 外部光斑 */
    3px 4px 10px rgba(255, 100, 150, 0.3),
    -4px 2px 8px rgba(100, 150, 255, 0.25),
    0 0 40px rgba(153, 0, 255, 0.2);
  transition: all 0.4s ease;
}

.crystal-button:hover {
  filter: hue-rotate(60deg) contrast(1.15);
  transform: translateY(-2px);
}
```

## 常见问题
- **颜色不够鲜艳**：渐变起始色饱和度不够，或被毛玻璃冲淡
- **没有晶体感**：缺少棱角滤镜层，加上 `contrast` + 内阴影
- **光斑不自然**：减少光斑数量，确保每个有明确的位置和颜色
- **悬停变色太突兀**：减小 `hue-rotate` 角度（30-60度）
