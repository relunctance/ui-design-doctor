---
name: ui-design-doctor-skill
description: "UI土味诊断器 — 诊断页面土味，给出量化打分 + 可执行优化建议。当用户说「诊断页面」「检查土味」「设计评审」「UI打分」「评估设计质量」时触发。"
triggers:
  - "诊断页面"
  - "检查土味"
  - "设计评审"
  - "UI打分"
  - "评估设计质量"
  - "ui design doctor"
category: design
author: relunctance
created: 2026-05-28
updated: 2026-05-29
version: 2.1.0
taste_skill:
  reference: "Leonxlnx/taste-skill"
  commit: "8e3f2a1"
  version_tag: "v2-experimental"
platforms: all
tags:
  - ui-design-doctor-skill
  - design
  - css
  - quality
  - review
  - taste-skill
---

# ui-design-doctor-skill

> UI 土味诊断器 — 诊断页面土味，给出量化打分 + 可执行优化建议。

## 触发条件

用户说：
- 「诊断页面」「检查土味」「设计评审」「UI打分」「评估设计质量」
- 或任何需要评估 UI 设计质量的场景

---

## 核心流程

```
用户: "帮我诊断下这个页面"
    ↓
[Step 1] 收集信息
    ↓ 10个问题（6必答 + 4扩展）
用户: 回答
    ↓
[Step 2] 确定权重配置
    ↓ balanced / B端 / C端 / 高端 / 内部
[Step 3] 读取页面
    ↓ browser-act screenshot + stealth-extract
[Step 4] 16维度打分
    ↓ 每项附带证据位置
[Step 5] 土味清单检查（26项）
    ↓ 每项附带扣分原因
[Step 6] 生成诊断报告
    ↓ Markdown 报告 + 研发执行清单
    ↓
[可选] 复诊对比
```

---

## Step 1：收集信息

### 1.1 必问问题（6个）

| # | 问题 | 目的 |
|---|------|------|
| 1 | 网站/产品类型是什么？（官网、SaaS、电商、社交、工具...） | 匹配设计语言 |
| 2 | 核心业务场景？（B2B、B2C、C端获客、内部工具...） | 评估专业度/亲切感 |
| 3 | 目标用户画像？（Z世代、职场人士、中老年、企业客户...） | 评估配色/交互复杂度 |
| 4 | 品牌定位？（高端奢侈、专业工具、大众消费、极简主义...） | 建立评判基准 |
| 5 | 有参考的竞品/设计风格吗？ | 了解用户审美基准 |
| 6 | 当前最困扰的「土味」现象是什么？ | 聚焦问题 |

### 1.2 扩展问题（4个）

| # | 问题 | 目的 |
|---|------|------|
| 7 | 技术栈是什么？（React/Vue/Angular/原生CSS...） | 影响代码读取方式 |
| 8 | 目标设备/分辨率？（Desktop优先/移动优先/响应式...） | 影响响应式评估基准 |
| 9 | 是否有现有设计系统文档或Token变量？ | 影响一致性评判 |
| 10 | 预算/时间限制？（P0紧急修复/版本迭代/重构） | 影响优化优先级排序 |

---

## Step 2：确定权重配置

根据业务场景选择权重配置：

| 场景 | 配置 |
|------|------|
| **balanced（默认）** | 通用场景 |
| **B端企业产品** | 可访问性×2，一致性×1.5 |
| **C端消费者产品** | 动效编排×1.5，配色克制×1.5 |
| **高端奢侈品牌** | 材质分级×2，光影层次×1.5 |
| **内部工具** | 性能感知×2，一致性×1.5 |

详细权重配置见：[references/weight-profiles.md](./references/weight-profiles.md)

---

## Step 3：读取页面

### 读取方式

| 方式 | 命令/方法 |
|------|----------|
| 本地文件 | `file:///` 路径直接读取 |
| URL | `browser-act screenshot` + `stealth-extract` |
| 代码片段 | 用户粘贴 CSS/HTML |

### Fallback 机制

| 失败场景 | Fallback |
|----------|----------|
| URL 无法访问 | 请求用户提供 HTML/CSS 文件 |
| browser-act 超时 | 使用 stealth-extract 或请求截图 |
| 读取失败 | 请求用户粘贴关键 CSS/HTML |
| 移动端页面 | 请求用户提供移动端截图 |

---

## Step 4：16维度打分体系

### 核心维度（60%）

| # | 维度 | 权重 | 评判要点 |
|---|------|------|----------|
| 1 | **光影层次** | 15% | 多层阴影、Bloom光晕、内发光、立体感 |
| 2 | **材质质感** | 10% | 噪点纹理、光泽高光、Matte→Glass分级 |
| 3 | **配色克制** | 12% | 主色占比、饱和度控制、Anti-Kitsch |
| 4 | **动效设计** | 12% | Spring物理感、Stagger进场、环境微动效 |
| 5 | **特效使用** | 10% | Aurora动画、光泽流光、Bloom分寸 |
| 6 | **一致性** | 8% | 组件风格统一、品牌DNA贯彻 |

### 基础维度（40%）

| # | 维度 | 权重 | 评判要点 |
|---|------|------|----------|
| 7 | **字体排版** | 6% | 字阶层次、留白节奏、行高舒适度 |
| 8 | **布局节奏** | 6% | 栅格系统、间距一致性、呼吸感 |
| 9 | **品牌契合** | 5% | 设计语言与品牌调性匹配 |
| 10 | **场景匹配** | 5% | 设计风格与业务场景匹配 |

### 专项维度

| # | 维度 | 权重 | 评判要点 |
|---|------|------|----------|
| 11 | **可访问性** | 10% | 对比度4.5:1、focus管理、motion开关 |
| 12 | **交互动效** | 8% | 按压反馈、拖拽态、Loading状态机 |
| 13 | **动效编排** | 7% | 入场顺序、Exit动画、状态切换 |
| 14 | **材质分级** | 5% | Matte→Satin→Gloss→Glass层级 |
| 15 | **性能感知** | 5% | 骨架屏、乐观更新、感知速度 |
| 16 | **字体渲染** | 5% | antialiased、liga/kern、平台适配 |

详细打分细则见：[references/scoring-rules.md](./references/scoring-rules.md)

---

## Step 5：土味清单检查（26项）

### 配色类

| # | 土味特征 | 扣分 |
|---|----------|------|
| 1 | 全屏渐变背景 | -2 |
| 2 | 三色并列高饱和度过艳 | -2 |
| 3 | 对比度不达标 | -2 |
| 4 | 土金色未处理 | -1 |

### 光影类

| # | 土味特征 | 扣分 |
|---|----------|------|
| 5 | 阴影全是黑色同半径 | -2 |
| 6 | Aurora只有静态blur无动画 | -1 |
| 7 | 光晕过大（>100px） | -1 |

### 动效类

| # | 土味特征 | 扣分 |
|---|----------|------|
| 8 | 按压无反馈 | -2 |
| 9 | 入场动画无stagger | -1 |
| 10 | 只有In没有Out | -1 |
| 11 | Loading状态跳跃 | -1 |
| 12 | 动效过多（每个hover都动） | -1 |

完整土味清单（26项原+15项Taste新增）见：[references/bad-taste.md](./references/bad-taste.md)

---

## Step 5.5：Taste Skill 规范检查（新增）

> 引用 Taste Skill v2-experimental（commit 8e3f2a1）规范，检查是否符合设计规范

### 5.5.1 三参数设置检查

检查 design.md 或用户提供的设计规范中是否包含三参数设置：

| 参数 | 说明 | 检查项 |
|------|------|--------|
| VARIANCE | 布局多样性（1-10） | 是否设置？值是否 ≥ 5？ |
| MOTION | 动效编排（1-10） | 是否设置？值是否 ≥ 5？ |
| DENSITY | 视觉密度（1-10） | 是否设置？值是否与场景匹配？ |

**Taste 规范**：
- VARIANCE ≥ 7：高多样性（现代不对称布局）
- VARIANCE ≤ 3：可接受居中对称
- MOTION ≥ 7：Spring 物理动效
- MOTION ≤ 3：简单 hover 动效即可

### 5.5.2 AI Default 模式检查

检查是否使用了以下 AI Default 模式（来自 [references/taste-index.md](./references/taste-index.md)）：

**配色类**：
- ❌ AI Purple/Blue 渐变 `gradient.*purple|blue`
- ❌ 全屏渐变背景
- ❌ 纯黑色同半径阴影 `box-shadow.*0\s+\d+px.*0`

**字体类**：
- ❌ Inter + slate-900 默认字体
- ❌ Fraunces/Instrument_Serif 默认衬线
- ❌ 未优化的字体加载（无 display=swap）

**布局类**：
- ❌ 居中 Hero 布局（VARIANCE≤4 除外）
- ❌ 居中三列特性卡片
- ❌ 纯文字 hero（无真实视觉）
- ❌ h-screen 代替 min-h-[100dvh]

**动效类**：
- ❌ window.addEventListener scroll（应用 IntersectionObserver）
- ❌ 每个 hover 都做动效
- ❌ glassmorphism 滥用

### 5.5.3 GSAP 骨架合规检查

如果代码使用了 GSAP/ScrollTrigger，检查是否遵循规范骨架：

| 骨架 | 正确用法 | 错误用法 |
|------|---------|---------|
| Sticky Stack | `pin: true` + `scrub: 1` | 每个 card 都 pin 到顶部 |
| Horizontal Pan | 动态计算 `scrollWidth` | 硬编码 `end: "+=3000"` |
| Scroll Reveal | `stagger` 分批显现 | 全部同时显现 |

详见：[references/code-snippets.md](./references/code-snippets.md)（GSAP 规范骨架）

### 5.5.4 设计系统合规检查

检查是否符合推荐的设计系统：

| Brief 类型 | 推荐方案 |
|-----------|---------|
| Microsoft/企业 SaaS | Fluent UI |
| Google 风格 | Material Web |
| IBM B2B | Carbon |
| 现代 SaaS | shadcn/ui |
| Tailwind 基础 | Tailwind v4 |

---

## Step 6：输出格式

> **重要**：同时输出两种格式
> - **JSON 格式**：供 AI-Agent 解析和自动化处理
> - **Markdown 格式**：供人类阅读

### 6.0 JSON 格式（AI-Agent 优先输出）

```json
{
  "diagnosis": {
    "version": "2.1.0",
    "timestamp": "2026-05-29T10:00:00Z",
    "product_type": "{type}",
    "business_scenario": "{scenario}",
    "total_score": 82.5,
    "grade": "B",
    "taste_compliance": {
      "variance": { "value": 6, "score": 0.8, "status": "pass", "reason": "部分居中布局" },
      "motion": { "value": 7, "score": 0.9, "status": "pass", "reason": "Spring 物理动效" },
      "density": { "value": 5, "score": 0.7, "status": "warning", "reason": "中等密度" }
    },
    "bad_taste_items": [
      { "id": 1, "category": "配色类", "desc": "全屏渐变背景", "deduct": -2, "location": "hero-section", "evidence": "style.css:42" },
      { "id": 33, "category": "配色类-T", "desc": "AI Purple/Blue 渐变", "deduct": -2, "location": "hero-gradient", "evidence": "tokens.css:15" },
      { "id": 37, "category": "字体类-T", "desc": "Inter + slate-900 默认", "deduct": -1, "location": "global", "evidence": "index.css:3" }
    ],
    "dimensions": [
      { "id": 1, "name": "光影层次", "score": 7, "weight": 0.15, "evidence": "card.css:42" },
      { "id": 2, "name": "材质质感", "score": 6, "weight": 0.10, "evidence": "button.css:15" },
      { "id": 17, "name": "设计规范符合度", "score": 7.5, "weight": 0.05, "evidence": "三参数设置正确" }
    ],
    "recommendations": [
      { "priority": "P0", "action": "移除 AI Purple 渐变，改用中性色", "files": ["tokens.css", "hero.css"] },
      { "priority": "P1", "action": "增加 VARIANCE 到 7 以上", "files": ["layout.css"] },
      { "priority": "P2", "action": "增加 Spring bounce easing", "files": ["motion.css"] }
    ],
    "gsap_compliance": {
      "status": "pass",
      "skeletons_used": ["Sticky Stack"],
      "violations": []
    },
    "design_system_compliance": {
      "status": "pass",
      "recommended": "shadcn/ui",
      "actual": "custom"
    }
  }
}
```

### 6.1 诊断报告（Markdown，人类可读）

```markdown
# UI 土味诊断报告

## 基本信息
- 产品类型：{type}
- 业务场景：{scenario}
- 诊断日期：{date}

## 综合评分：{score}/100（{grade}）

| 维度 | 得分 | 状态 |
|------|------|------|
| 光影层次 | 7/10 | ✅ |
| 材质质感 | 4/10 | ⚠️ |
| ... | ... | ... |

## 土味扣分项

| # | 特征 | 位置 | 证据 |
|---|------|------|------|
| 1 | 全屏紫蓝渐变 | hero-section | `style.css:42` |

## 优化建议（按优先级）

### 🔴 P0 - 立即修复
1. **Aurora动画**：@keyframes横向漂移

### 🟡 P1 - 下版本优化
2. **动效Spring bounce**：cubic-bezier(0.34,1.56,0.64,1)
```

### 6.2 研发执行清单

```json
{
  "p0": [
    {"file": "tokens.css", "change": "新增多层阴影变量"}
  ],
  "p1": [
    {"file": "motion.css", "change": "添加Spring bounce easing"}
  ]
}
```

---

## 证据提取规范

每项打分必须附带证据：

```markdown
| 维度 | 得分 | 证据 |
|------|------|------|
| 光影层次 | 6/10 | `components.css:142` - 单层阴影 |
```

格式：`{文件名}:{行号}` 或 `{选择器}`

---

## 诊断复现机制

每次诊断自动保存到 `learns/diagnosis-history/`：

```
learns/diagnosis-history/
├── 2026-05-28-143000-product-name.md
├── 2026-05-29-100000-product-name.md
└── ...
```

### 二次复诊对比

```markdown
## 复诊对比报告

| 诊断时间 | 版本 | 总分 | 变化 |
|----------|------|------|------|
| 2026-05-28 | v1.0 | 68/100 | 基准 |
| 2026-06-01 | v1.1 | 76/100 | +8 ↑ |
```

---

## 文件结构

```
ui-design-doctor-skill/
├── SKILL.md                  # 主文件（核心流程）
├── README.md                 # 入口文档
├── learns/
│   └── README.md
└── references/
    ├── README.md             # 索引
    ├── scoring-rules.md       # 16+1维度打分细则
    ├── bad-taste.md          # 土味清单（26项原+15项Taste新增）
    ├── code-snippets.md       # CSS片段（13个原+5个GSAP骨架）
    ├── optimization-priority.md # P0/P1/P2优先级
    ├── weight-profiles.md     # 权重配置（5种场景）
    └── taste-index.md        # Taste Skill 规范引用索引（新增）
```

---

## 版本历史

| 日期 | 版本 | 说明 |
|------|------|------|
| 2026-05-28 | v1.0 | 初始创建 |
| 2026-05-29 | v2.0 | Taste Skill 整合，新增 15 项土味 + 第 17 维度 |
| 2026-05-29 | v2.1 | 新增 Step 5.5 + JSON 输出格式 |
