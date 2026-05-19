# 3D 翻转卡片 (3D Flip Card)

## 核心目标
用 CSS 3D 变换实现卡片翻转效果，配合伪元素灯光效果打造真实感。

## 实现步骤

### 1. 3D 透视容器
```css
.card-container {
  perspective: 1000px;  /* 透视距离 */
}
```
- `perspective` 值越小透视越强（夸张），越大越平缓
- 800-1500px 是常用范围

### 2. 正反面的 3D 变换
```css
.card {
  position: relative;
  transform-style: preserve-3d;  /* 保持 3D 空间 */
  transition: transform 0.6s ease;
}

.card:hover {
  transform: rotateY(180deg);  /* 悬停翻转 */
}

.card-front,
.card-back {
  position: absolute;
  width: 100%; height: 100%;
  backface-visibility: hidden;  /* 背面不可见 */
}

.card-front {
  transform: rotateY(180deg);  /* 正面初始翻转，翻过来才可见 */
}

.card-back {
  /* 默认朝前 */
}
```

### 3. 灯光效果（反面）
- 在反面加一层 99% 宽高的覆盖容器
- 用伪元素创建线性渐变模拟灯光：
  ```css
  .back-overlay::after {
    content: '';
    position: absolute;
    width: 100%; height: 200%;
    background: linear-gradient(
      120deg,
      transparent 30%,
      rgba(255, 255, 255, 0.15) 50%,
      transparent 70%
    );
    animation: light-sweep 3s ease-in-out infinite;
  }

  @keyframes light-sweep {
    0% { transform: translateX(-100%) translateY(-50%); }
    100% { transform: translateX(100%) translateY(-50%); }
  }
  ```

### 4. 光晕效果（正面）
- 用圆弧 + 位移创建：
  ```css
  .glow {
    width: 60%; height: 60%;
    border-radius: 50%;
    background: radial-gradient(
      circle,
      rgba(255, 255, 255, 0.15),
      transparent 70%
    );
    position: absolute;
    animation: glow-pulse 2s ease-in-out infinite alternate;
  }
  ```

## 关键要点
- `transform-style: preserve-3d` 必须在翻转容器上
- `backface-visibility: hidden` 必须在正反两面都设置
- 正面初始 `rotateY(180deg)` 是因为翻转后它才应该是"正面"
- 灯光效果用伪元素 + 线性渐变 + 位移动画

## 关键参数参考
```css
.card-container {
  perspective: 1000px;
  width: 300px; height: 400px;
}

.card {
  position: relative;
  width: 100%; height: 100%;
  transform-style: preserve-3d;
  transition: transform 0.7s cubic-bezier(0.4, 0, 0.2, 1);
}

.card:hover {
  transform: rotateY(180deg);
}

.card-front, .card-back {
  position: absolute;
  inset: 0;
  backface-visibility: hidden;
  border-radius: 16px;
}

.card-front {
  transform: rotateY(180deg);
}
```

## 常见问题
- **翻转后看到反面透过来**：检查 `backface-visibility: hidden` 是否两面都设置了
- **没有 3D 感**：`perspective` 值太大或缺少 `transform-style: preserve-3d`
- **翻转方向不对**：检查是 `rotateY` 还是 `rotateX`，以及正面的初始角度
- **灯光不自然**：调整渐变角度和宽度，确保扫过的速度均匀
