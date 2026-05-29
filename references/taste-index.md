# Taste Skill 规范引用索引

> ui-design-doctor-skill 通过此文件引用 Taste Skill 全部规范
> 版本锁定：按 commit SHA 而非版本号
> 
> **注意**：此文件是 ui-design-doctor-skill 的子模块，不修改 Taste Skill 源文件

## 版本信息

| 字段 | 值 |
|------|-----|
| Reference | Leonxlnx/taste-skill |
| Commit SHA | 8e3f2a1 |
| Version Tag | v2-experimental |
| Cache Strategy | install_on_demand |
| 整合日期 | 2026-05-29 |

## 规范内容索引

### 1. 三参数设计（DESIGN VARIANCE / MOTION / DENSITY）

**取值范围**：1-10

| 参数 | 说明 | 极端表现 |
|------|------|---------|
| VARIANCE | 布局多样性 | 低=居中对称，高=不对称现代 |
| MOTION | 动效编排 | 低=hover简单动效，高=scroll/物理spring |
| DENSITY | 视觉密度 | 低=大量留白，高=密集仪表盘 |

**AI-Agent 提示**：生成 UI 时必须设置这三个参数，并在土味诊断时检查是否合理。

### 2. 禁用 AI Default 模式

#### 配色禁用（AI Default Purple/Blue 渐变）

| # | 禁用项 | 扣分 | 检查正则 |
|---|--------|------|---------|
| 27 | AI Purple/Blue 渐变 | -2 | `gradient.*purple\|blue\|#[0-9a-f]{6}` |
| 28 | 全屏渐变背景 | -2 | `min-h-screen.*gradient` |
| 29 | 纯黑色同半径阴影 | -2 | `box-shadow.*0\s+\d+px.*0` |
| 30 | warm-craft 默认调色 | -1 | `#f5f1ea\|#b08947` |

#### 字体禁用（AI Default 字体栈）

| # | 禁用项 | 扣分 | 检查方法 |
|---|--------|------|---------|
| 31 | Inter + slate-900 默认 | -1 | CSS font-family 顺序 |
| 32 | Fraunces/Instrument_Serif 默认衬线 | -2 | 字体加载列表 |
| 33 | 未优化的字体加载（无 display=swap） | -1 | Google Fonts URL 检查 |

#### 布局禁用（AI Default 布局）

| # | 禁用项 | 扣分 | 检查方法 |
|---|--------|------|---------|
| 34 | 居中 Hero 布局（VARIANCE≤4 除外） | -1 | HTML 结构分析 |
| 35 | 居中三列特性卡片 | -1 | Flex/Grid 布局 |
| 36 | 纯文字 hero（无真实视觉） | -2 | img/svg 存在性 |
| 37 | div 伪造截图 | -2 | 组件结构 |
| 38 | h-screen 代替 min-h-[100dvh] | -1 | CSS 检查 |

#### 动效禁用（AI Default 动效）

| # | 禁用项 | 扣分 | 检查方法 |
|---|--------|------|---------|
| 39 | 每个 hover 都做动效 | -1 | CSS :hover 数量 |
| 40 | window.addEventListener scroll | -2 | JS 代码（应用 IntersectionObserver） |
| 41 | 禁用 glassmorphism | -1 | backdrop-filter |

### 3. 设计系统规范

| Brief 类型 | 推荐方案 |
|-----------|---------|
| Microsoft/企业 SaaS | Fluent UI |
| Google 风格 | Material Web |
| IBM B2B | Carbon |
| 现代 SaaS | shadcn/ui |
| Tailwind 基础 | Tailwind v4 |

### 4. GSAP 规范骨架

#### 4.1 Sticky Stack（粘性堆叠）

用于视差滚动效果，多个 card 按顺序 pin 在视口内。

```typescript
// ✅ 正确：使用 pin + scrub 实现粘性堆叠
const cards = document.querySelectorAll('.card');
cards.forEach((card, i) => {
  gsap.to(card, {
    scrollTrigger: {
      trigger: '.container',
      start: `top+=${i * 100} top`, // 每个 card 错开 100px
      end: 'bottom bottom',
      pin: true,
      scrub: 1,
    }
  });
});

// ❌ 错误：每个 card 都 pin 到顶部
// gsap.to(card, { scrollTrigger: { pin: true } }); // 错误！
```

#### 4.2 Horizontal Pan（横向滚动）

用于横向滚动面板，通常配合 pin 使用。

```typescript
// ✅ 正确：计算可滚动宽度
const container = document.querySelector('.pan-container');
const scrollWidth = container.scrollWidth - window.innerWidth;

gsap.to(container, {
  x: -scrollWidth,
  scrollTrigger: {
    trigger: '.wrapper',
    start: 'top top',
    end: () => `+=${scrollWidth}`,
    pin: true,
    scrub: 1,
    anticipatePin: 1,
  }
});

// ❌ 错误：硬编码 end 值
// end: "+=3000" // 错误！
```

#### 4.3 Scroll Reveal Stagger（滚动显现）

用于元素进入视口时分批显现。

```typescript
// ✅ 正确：使用 stagger 实现批次显现
const items = document.querySelectorAll('.reveal-item');

ScrollTrigger.create({
  trigger: '.reveal-container',
  start: 'top 80%',
  onEnter: () => {
    gsap.from(items, {
      y: 50,
      opacity: 0,
      stagger: 0.1,  // 每隔 0.1s 显现一个
      duration: 0.8,
      ease: 'power2.out'
    });
  }
});

// ❌ 错误：不用 stagger，全部同时显现
// ❌ 错误：使用 jQuery 动画而非 GSAP
```

### 5. Motion 参数对应

| MOTION 值 | GSAP 方案 | 动画时长 | stagger 间隔 |
|-----------|----------|---------|-------------|
| 1-3 | 简单 opacity 变化 | 0.3s | 0.05s |
| 4-6 | translate + opacity | 0.5-0.8s | 0.1s |
| 7-10 | 完整物理 spring | 0.8-1.2s | 0.15s |

### 6. 禁用模式清单

```typescript
// ❌ 禁用：jQuery 动画
$('.item').animate({ opacity: 0 });  // 错误！

// ❌ 禁用：原生 scroll 事件（在动画中）
window.addEventListener('scroll', () => { ... });  // 错误！用 IntersectionObserver

// ❌ 禁用：linear 缓动
gsap.to('.item', { duration: 1, ease: 'linear' });  // 错误！无物理感
```

### 7. 完整规范链接

> 完整规范见 Taste Skill 源文件（按 SHA 锁定）：
> `https://raw.githubusercontent.com/Leonxlnx/taste-skill/8e3f2a1/skills/taste-skill/SKILL.md`

---

## 变更记录

| 日期 | 变更内容 | Commit |
|------|---------|--------|
| 2026-05-29 | 初始创建，从 Taste Skill v2-experimental 引用 | - |
