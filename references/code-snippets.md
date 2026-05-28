# 可执行CSS片段模板（13个）

> 诊断后可直接给研发执行的代码片段。

## 1. 多层阴影系统

```css
/* tokens.css — 多层阴影变量 */
--shadow-layer-1: 0 1px 2px rgba(0,0,0,0.3);
--shadow-layer-2: 0 4px 8px rgba(0,0,0,0.2), 0 2px 4px rgba(0,0,0,0.15);
--shadow-layer-3: 0 8px 16px rgba(0,0,0,0.2), 0 4px 8px rgba(0,0,0,0.15);
--shadow-layer-4: 0 16px 32px rgba(0,0,0,0.2), 0 8px 16px rgba(0,0,0,0.15);
--shadow-glow: 0 0 40px 8px rgba(99,102,241,0.3); /* Bloom光晕 */

/* 组件使用 */
.card {
  box-shadow: var(--shadow-layer-3), inset 0 1px 0 rgba(255,255,255,0.05);
}
.btn-primary:hover {
  box-shadow: var(--shadow-glow); /* Bloom效果 */
}
```

---

## 2. Spring Bounce Easing

```css
/* motion.css */
--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);   /* 弹跳感 */
--ease-smooth: cubic-bezier(0.4, 0, 0.2, 1);          /* 自然减速 */
--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);       /* 快出慢停 */

/* 按钮hover */
.btn {
  transition: transform 200ms var(--ease-spring), box-shadow 200ms var(--ease-smooth);
}
.btn:hover {
  transform: translateY(-2px);
}
```

---

## 3. Aurora 极光动画

```css
/* 极光动画 */
@keyframes aurora-drift {
  0%, 100% { transform: translateX(0) rotate(0deg); }
  50% { transform: translateX(10%) rotate(3deg); }
}

.aurora-bg {
  animation: aurora-drift 15s ease-in-out infinite;
  will-change: transform;
}
```

---

## 4. 按压反馈系统

```css
/* 按钮按压反馈 */
.btn {
  transition: transform 150ms var(--ease-spring), box-shadow 150ms var(--ease-smooth);
}
.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.2);
}
.btn:active {
  transform: scale(0.97) translateY(0);
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
}
```

---

## 5. Stagger 卡片进场

```css
/* CSS */
.gallery-card {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 400ms var(--ease-out-expo), transform 400ms var(--ease-out-expo);
}
.gallery-card.visible {
  opacity: 1;
  transform: translateY(0);
}

/* JS (IntersectionObserver) */
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry, index) => {
    if (entry.isIntersecting) {
      setTimeout(() => {
        entry.target.classList.add('visible');
      }, index * 80);
    }
  });
}, { threshold: 0.1 });
```

---

## 6. 边框渐变光泽

```css
/* 金属边框效果 */
.card {
  position: relative;
  background: var(--color-surface);
  border-radius: 16px;
}
.card::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1px;
  background: linear-gradient(135deg, rgba(255,255,255,0.2), rgba(255,255,255,0.05));
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}
.card:hover::before {
  background: linear-gradient(135deg, rgba(255,255,255,0.4), rgba(201,160,160,0.2), rgba(255,255,255,0.2));
}
```

---

## 7. 玻璃态增强

```css
/* 玻璃态边框 */
.glass {
  background: rgba(28, 24, 48, 0.6);
  backdrop-filter: blur(20px);
  position: relative;
}
.glass::after {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  border: 1px solid transparent;
  background: linear-gradient(135deg, rgba(255,255,255,0.15) 0%, transparent 50%, rgba(0,0,0,0.1) 100%);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}
```

---

## 8. 字体渲染优化

```css
/* 字体渲染优化 */
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
  font-feature-settings: "liga" 1, "kern" 1;
}

/* 暗色模式下的文字渲染 */
@media (prefers-color-scheme: dark) {
  body {
    -webkit-font-smoothing: subpixel-antialiased;
  }
}
```

---

## 9. Loading 状态机

```css
/* Loading 状态过渡 */
.btn {
  position: relative;
  overflow: hidden;
}
.btn .spinner,
.btn .checkmark {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 300ms var(--ease-smooth);
}
.btn.loading .spinner { opacity: 1; }
.btn.success .checkmark { opacity: 1; }
.btn.loading .btn-text,
.btn.success .btn-text {
  opacity: 0;
}
```

---

## 10. 光泽流光动效

```css
/* 按钮光扫过动效 */
.btn::after {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
  transition: left 500ms var(--ease-smooth);
}
.btn:hover::after {
  left: 100%;
}
```

---

## 11. 背景点阵网格

```css
/* 科技感点阵网格 */
.hero {
  background-image: radial-gradient(rgba(255,255,255,0.03) 1px, transparent 1px);
  background-size: 24px 24px;
}
```

---

## 12. 材质分级变量

```css
/* tokens.css — 材质分级 */
:root {
  /* L1 Matte（哑光） */
  --surface-matte: #1C1B2A;
  --shadow-matte: 0 2px 8px rgba(0,0,0,0.3);

  /* L2 Satin（绸面） */
  --surface-satin: linear-gradient(135deg, #252336 0%, #1E1C2E 100%);
  --shadow-satin: 0 4px 16px rgba(0,0,0,0.25), 0 2px 4px rgba(0,0,0,0.15);

  /* L3 Gloss（光泽） */
  --surface-gloss: linear-gradient(135deg, rgba(255,255,255,0.08) 0%, transparent 50%);
  --shadow-gloss: 0 8px 32px rgba(0,0,0,0.3);

  /* L4 Glass（玻璃） */
  --surface-glass: rgba(28, 24, 48, 0.6);
  --backdrop-glass: blur(20px);
  --border-glass: 1px solid rgba(255,255,255,0.1);
}
```

---

## 13. 对比度检查函数

```css
/* WCAG 对比度计算 */
:root {
  /* 通过 4.5:1 的组合示例 */
  --text-on-dark: #E8E6F0;  /* on #1C1830 */
  --text-muted: #A09CB0;    /* on #1C1830, 3:1+ */
  --accent-on-light: #5B5BD6; /* on #F8F7FC */
}
```
