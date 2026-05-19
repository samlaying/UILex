# 硅胶拟态效果 (Silicone Neumorphism)

## 核心目标
用最简单的方法实现具有硅胶质感的凹凸效果，通过双层阴影 + 背景渐变完成。

## 实现步骤

### 1. 背景色选择（关键前提）
- **绝对不要用纯白 `#ffffff`**
- 使用带灰度的色值，如 `#e0e0e0`、`#e8e8e8`、`#f0f0f0`
- 纯白背景会让阴影失去对比度，硅胶感完全消失

### 2. 双层阴影（核心）
叠加两层 `box-shadow`：
- **右下阴影（加深色）**：取背景色的加深版本
  - 偏移量：6-10px, 6-10px
  - 模糊半径 ≈ 偏移量 × 2（12-20px）
  - 颜色：背景色 RGB 各减 30-50
- **左上阴影（提亮色）**：取背景色的提亮版本
  - 偏移量：-6 到 -10px, -6 到 -10px
  - 模糊半径 ≈ 偏移量 × 2
  - 颜色：背景色 RGB 各加 30-50

### 3. 背景渐变（质感开关）
- 直接套用刚才那两组阴影色：
  ```css
  /* 凹陷效果 */
  background: linear-gradient(
    145deg,
    /* 加深色（阴影色）*/ rgb(darker),
    /* 提亮色（高光色）*/ rgb(lighter)
  );

  /* 凸起效果 — 反转渐变方向即可 */
  background: linear-gradient(
    145deg,
    /* 提亮色（高光色）*/ rgb(lighter),
    /* 加深色（阴影色）*/ rgb(darker)
  );
  ```
- **反转渐变颜色顺序** = 从凹变凸，仅此一个改动

### 4. 圆角配合
- `border-radius: 15-25px` 配合硅胶感
- 太小的圆角（<10px）会失去柔软感
- 太大的圆角（>30px）会变成球体感

## 关键参数公式
```
模糊半径 = |偏移量| × 2
阴影色 = 背景色 ± (30~50) RGB
```

## 关键参数参考（以 #e0e0e0 背景为例）
```css
/* 凹陷效果 */
.neumorphic-inset {
  background: #e0e0e0;
  background: linear-gradient(145deg, #c8c8c8, #f8f8f8);
  box-shadow:
    8px 8px 16px #b8b8b8,   /* 右下加深 */
    -8px -8px 16px #ffffff;  /* 左上提亮 */
  border-radius: 20px;
}

/* 凸起效果 */
.neumorphic-outset {
  background: #e0e0e0;
  background: linear-gradient(145deg, #f8f8f8, #c8c8c8);
  box-shadow:
    8px 8px 16px #b8b8b8,
    -8px -8px 16px #ffffff;
  border-radius: 20px;
}
```

## 常见问题
- **没有立体感**：背景色太白，换成带灰度的色值
- **凹凸不明显**：偏移量太小或阴影色差不够，增大到 30-50 RGB 差值
- **边缘太硬**：模糊半径不够，确保 = 偏移量 × 2
- **颜色不协调**：确保阴影色是从背景色推导出来的，不要用随意的灰色
