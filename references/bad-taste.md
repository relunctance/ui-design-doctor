# 土味清单（26项）

> 每项土味特征对应扣分，诊断时必须逐一检查。

## 配色类（-2分项）

| # | 土味特征 | 示例 |
|---|----------|------|
| 1 | 全屏渐变背景 | `background: linear-gradient(135deg, #6366F1, #D946EF)` |
| 2 | 渐变色占比 > 50% 页面面积 | 背景/卡片大面积渐变 |
| 3 | 对比度不达标（Primary在Surface上） | #6366F1 on #1C1830 < 4.5:1 |

## 配色类（-1分项）

| # | 土味特征 | 示例 |
|---|----------|------|
| 4 | 三色并列色盲不可区分 | Cyan + Fuchsia + Rose 并列 |
| 5 | 高饱和度彩色大字体标题 | 72px 紫色渐变标题 |
| 6 | 土金色未处理 | Rose Gold #C9A87C 偏俗气 |
| 7 | 标题颜色比主色还艳 | 标题用高饱和渐变色 |

## 光影类（-1~2分项）

| # | 土味特征 | 示例 |
|---|----------|------|
| 8 | 阴影全是黑色且模糊半径一样 | 所有卡片都是 `0 4px 20px rgba(0,0,0,0.3)` |
| 9 | 全屏 glassmorphism 不分主次 | 所有卡片都加 blur |
| 10 | 光晕过大（> 100px blur） | `box-shadow: 0 0 150px` |
| 11 | 装饰元素过多（闪亮、光晕滥用） | 到处都是 `box-shadow: 0 0 60px` |
| 12 | Aurora 只有静态 blur 无动画 | 极光背景不流动 |

## 动效类（-0.5~2分项）

| # | 土味特征 | 示例 |
|---|----------|------|
| 13 | hover 只有颜色变化没有动效 | `hover { background: #333 }` 无 transform |
| 14 | 按压无反馈（无scale/shadow变化） | mousedown时完全没反应 |
| 15 | 入场动画同时淡入无stagger | Gallery卡片全部一起出现 |
| 16 | 只有In没有Out动画 | Modal关闭时直接消失 |
| 17 | Loading状态跳跃无过渡 | spinner直接跳到success |
| 18 | 动效过多（每个hover都动） | 所有元素hover都有transform动画 |
| 19 | 状态切换突兀无过渡 | Toggle on/off 直接跳 |
| 20 | 所有动画 duration 一样 | transition 全部 `0.3s` |

## 排版类（-0.5~1分项）

| # | 土味特征 | 示例 |
|---|----------|------|
| 21 | 字体加粗滥用 | 整个页面 h1-h6 都是 font-weight: 800 |
| 22 | 字体大小跳级跳跃 | 12px → 24px，中间无过渡 |
| 23 | 所有文本都是同一颜色 | 标题/正文/辅助文字颜色一样 |
| 24 | 字体加载顺序错误（FOIT/FOUT） | 文字闪烁或样式跳动 |
| 25 | 滚动条样式全屏改造 | 强制改造系统滚动条 |
| 26 | 全站深色模式强制覆盖系统偏好 | 未尊重 `prefers-color-scheme` |

## 功能类（-1~2分项）

| # | 土味特征 | 示例 |
|---|----------|------|
| 27 | Modal内容超长无滚动，挤压其他元素 | 溢出处理不当 |
| 28 | 装饰性元素超过内容10%面积 | 背景光晕/粒子过多 |
| 29 | 对话气泡/标签滥用圆角 | 所有标签都是 pill 形状 |
| 30 | 按钮样式不统一（边框/填充混淆） | 边框按钮和填充按钮毫无区分 |
| 31 | 图标风格不统一 | fill图标和outline图标混用 |
| 32 | 使用系统默认字体 | 未加载任何自定义字体 |

---

## Taste Skill 特有土味（#33-47）

> 以下土味检查项来自 Taste Skill v2-experimental（commit 8e3f2a1）
> 新增 15 项，按 4 类分类

### 配色类-T（#33-36）

| # | 土味特征 | 扣分 | 检查正则 |
|---|----------|------|---------|
| 33 | AI Purple/Blue 渐变默认 | -2 | `gradient.*purple\|blue\|#[0-9a-f]{6}` |
| 34 | 全屏渐变背景 | -2 | `min-h-screen.*gradient` |
| 35 | 纯黑色同半径阴影 | -2 | `box-shadow.*0\s+\d+px.*0` |
| 36 | warm-craft 默认调色 | -1 | `#f5f1ea\|#b08947` |

### 字体类-T（#37-39）

| # | 土味特征 | 扣分 | 检查方法 |
|---|----------|------|---------|
| 37 | Inter + slate-900 默认字体 | -1 | CSS font-family 顺序 |
| 38 | Fraunces/Instrument_Serif 默认衬线 | -2 | 字体加载列表 |
| 39 | 未优化的字体加载（无 display=swap） | -1 | Google Fonts URL 检查 |

### 布局类-T（#40-44）

| # | 土味特征 | 扣分 | 检查方法 |
|---|----------|------|---------|
| 40 | 居中 Hero 布局（VARIANCE≤4 除外） | -1 | HTML 结构分析 |
| 41 | 居中三列特性卡片 | -1 | Flex/Grid 布局 |
| 42 | 纯文字 hero（无真实视觉） | -2 | img/svg 存在性 |
| 43 | div 伪造截图 | -2 | 组件结构 |
| 44 | h-screen 代替 min-h-[100dvh] | -1 | CSS 检查 |

### 动效类-T（#45-47）

| # | 土味特征 | 扣分 | 检查方法 |
|---|----------|------|---------|
| 45 | 每个 hover 都做动效 | -1 | CSS :hover 数量 |
| 46 | window.addEventListener scroll | -2 | JS 代码（应用 IntersectionObserver） |
| 47 | 禁用 glassmorphism | -1 | backdrop-filter |

### 检查命令

```bash
# 配色类-T
grep -r "gradient" src/**/*.css | grep -i "purple\|blue" | wc -l

# 字体类-T
grep -r "Inter" src/**/*.css | grep -i "slate-900" | wc -l

# 布局类-T
grep -r "h-screen" src/**/*.css | wc -l

# 动效类-T
grep -r "addEventListener.*scroll" src/**/*.js | wc -l
```

### 扣分汇总

| 类别 | 数量 | 最大扣分 |
|------|------|---------|
| 配色类（原） | 7 项 | -10 |
| 光影类（原） | 5 项 | -8 |
| 动效类（原） | 8 项 | -9 |
| 排版类（原） | 6 项 | -6 |
| 功能类（原） | 6 项 | -10 |
| **配色类-T（新增）** | 4 项 | -7 |
| **字体类-T（新增）** | 3 项 | -4 |
| **布局类-T（新增）** | 5 项 | -7 |
| **动效类-T（新增）** | 3 项 | -4 |
| **合计** | **47 项** | **-65** |

---

## Anti-Kitsch 配色建议

### Aurora 三色降饱和方案

```css
/* 改前 */
--color-primary: #6366F1;
--color-secondary: #D946EF;
--color-accent: #22D3EE;

/* 改后（降10-15%饱和度） */
--color-primary: #5B5BD6;
--color-secondary: #C23DD1;
--color-accent: #1FB8CC;
```

### Rose Gold 改 Champagne 方案

```css
/* 改前 — 偏金色俗气 */
--color-premium: #C9A87C;
--gradient-aurora-premium: linear-gradient(135deg, #C9A87C 0%, #D4BC9A 50%, #E8D5B7 100%);

/* 改后 — 偏粉色更高级 */
--color-premium: #C9A0A0;
--gradient-aurora-premium: linear-gradient(135deg, #C9A0A0 0%, #D4B8B0 50%, #E8D0C8 100%);
```
