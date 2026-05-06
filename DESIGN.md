# DESIGN.md

> 在温暖的光中遇见另一个自己 — 暖色编辑 × 游戏人格探索

## 1. Visual Theme & Atmosphere

**Style**: Warm Cream（奶油编辑 × 温暖商务混搭）
**Keywords**: 温暖、安全、探索、柔和、纸质感、对话、自我发现、游戏、信任、呼吸
**Tone**: 温暖而安全 — NOT 冰冷科技、NOT 喧闹花哨、NOT 暗黑神秘
**Feel**: 像在一个温暖的午后，坐在柔软的沙发上，和一位值得信任的朋友聊自己在游戏中的样子

**Interaction Tier**: L2 流畅交互
**Dependencies**: CSS + IntersectionObserver + GSAP (ScrollTrigger)

## 2. Color Palette & Roles

```css
:root {
  --bg: #F5F0EA;
  --surface: #FFFFFF;
  --surface-alt: #FBF8F4;
  --surface-hover: #F0EBE3;
  --surface-warm: #FFF8F0;
  --surface-warm-hover: #FFF0E0;

  --border: #E0D8CC;
  --border-hover: #C8BFB2;
  --border-accent: rgba(196, 92, 60, 0.25);

  --text: #2C2418;
  --text-secondary: #6B5E4F;
  --text-tertiary: #9B8E7E;

  --accent: #C45C3C;
  --accent-hover: #D4724F;
  --accent-secondary: #2C7A5F;
  --accent-warm: #E89830;

  --bg-rgb: 245, 240, 234;
  --accent-rgb: 196, 92, 60;
  --accent-secondary-rgb: 44, 122, 95;
  --accent-warm-rgb: 232, 152, 48;

  --success: #2C7A5F;
  --error: #C4392C;
  --warning: #E89830;
}
```

**Color Rules:**
- 所有颜色通过 CSS 变量引用，禁止硬编码 hex
- 主色赭石（#C45C3C）用于核心交互和品牌标识，辅色苔绿（#2C7A5F）用于成功/积极状态
- 暖色琥珀（#E89830）用于点缀和温暖感
- 同一 section 内只用一个强调色系
- 背景保持暖色调，避免冷灰

## 3. Typography Rules

**Font Stack:**
```css
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500;600;700&family=Noto+Serif+SC:wght@600;700&family=LXGW+WenKai:wght@400;700&family=Playfair+Display:wght@600;700;800;900&family=DM+Sans:wght@400;500;600;700&display=swap');
```

| Role | Font | Size | Weight | Line Height | Letter Spacing |
|------|------|------|--------|-------------|----------------|
| Hero H1 | Playfair Display, Noto Serif SC | 3.75rem (60px) | 800 | 1.15 | -0.02em |
| Section H2 | Playfair Display, Noto Serif SC | 2rem (32px) | 700 | 1.3 | -0.01em |
| H3 | DM Sans, Noto Sans SC | 1.25rem (20px) | 600 | 1.4 | — |
| Body | DM Sans, Noto Sans SC | 1rem (16px) | 400 | 1.7 | 0.02em |
| Body Large | DM Sans, Noto Sans SC | 1.125rem (18px) | 400 | 1.7 | 0.02em |
| Label | DM Sans, Noto Sans SC | 0.75rem (12px) | 600 | 1.5 | 0.1em |
| Chat Message | DM Sans, Noto Sans SC | 0.9375rem (15px) | 400 | 1.65 | 0.01em |
| Accent/Decor | LXGW WenKai, Noto Serif SC | varies | 400 | 1.6 | 0.02em |

**Typography Rules:**
- 中文内容：Noto Sans SC / Noto Serif SC 在前，Playfair Display / DM Sans 作为英文 fallback
- Heading weight ≥ 700
- 中文行高 ≥ 1.7，字距 0.02em
- 正文字号 ≥ 15px
- 装饰性文字可用 LXGW WenKai（楷体）增添书卷气

**NEVER use**: Comic Sans, Papyrus, SimSun, Times New Roman

**Text Decoration:**
- Hero h1: 无渐变、soft shadow（温暖商务 + 衬线标题 + 深色文字）
- Section h2: 无渐变、无投影（克制）
- 正文 p: 无装饰

## 4. Component Stylings

### Buttons
```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 28px;
  border-radius: 12px;
  font-family: 'DM Sans', 'Noto Sans SC', sans-serif;
  font-size: 0.9375rem;
  font-weight: 600;
  letter-spacing: 0.01em;
  cursor: pointer;
  border: none;
  transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}
.btn-primary {
  background: var(--accent);
  color: #FFFFFF;
  box-shadow: 0 2px 8px rgba(var(--accent-rgb), 0.2);
}
.btn-primary:hover {
  background: var(--accent-hover);
  box-shadow: 0 4px 16px rgba(var(--accent-rgb), 0.3);
  transform: translateY(-1px);
}
.btn-primary:active {
  transform: translateY(0) scale(0.97);
  box-shadow: 0 1px 4px rgba(var(--accent-rgb), 0.2);
}
.btn-primary:focus-visible {
  outline: 2px solid var(--accent-hover);
  outline-offset: 3px;
}
.btn-primary:disabled {
  opacity: 0.4;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}
.btn-ghost {
  background: transparent;
  color: var(--text-secondary);
  border: 1px solid var(--border);
}
.btn-ghost:hover {
  color: var(--text);
  border-color: var(--border-hover);
  background: var(--surface-hover);
}
.btn-ghost:active {
  background: var(--surface-alt);
}
.btn-ghost:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 3px;
}
.btn-ghost:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}
.btn-warm {
  background: var(--surface-warm);
  color: var(--accent);
  border: 1px solid rgba(var(--accent-rgb), 0.15);
}
.btn-warm:hover {
  background: var(--surface-warm-hover);
  border-color: rgba(var(--accent-rgb), 0.3);
  box-shadow: 0 2px 8px rgba(var(--accent-rgb), 0.1);
}
.btn-warm:active {
  background: var(--surface-warm);
}
.btn-warm:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 3px;
}
```

### Cards
```css
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 24px;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
}
.card:hover {
  border-color: var(--border-hover);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.06);
  transform: translateY(-2px);
}
.card:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}
```

### Navigation
```css
.nav {
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 100;
  padding: 16px 0;
  background: transparent;
  backdrop-filter: none;
  border-bottom: 1px solid transparent;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
.nav.scrolled {
  background: rgba(var(--bg-rgb), 0.9);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  border-bottom-color: var(--border);
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
  padding: 12px 0;
}
.nav-link {
  color: var(--text-secondary);
  font-size: 0.875rem;
  font-weight: 500;
  transition: color 0.2s ease;
  text-decoration: none;
}
.nav-link:hover {
  color: var(--accent);
}
.nav-link:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
  border-radius: 4px;
}
```

### Links
```css
.link {
  color: var(--accent);
  text-decoration: none;
  position: relative;
  transition: color 0.2s ease;
}
.link::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 1.5px;
  background: var(--accent-hover);
  transition: width 0.3s ease;
}
.link:hover {
  color: var(--accent-hover);
}
.link:hover::after {
  width: 100%;
}
.link:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 3px;
  border-radius: 2px;
}
```

### Tags / Badges
```css
.tag {
  display: inline-flex;
  align-items: center;
  padding: 4px 12px;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  background: rgba(var(--accent-rgb), 0.08);
  color: var(--accent);
  border: 1px solid rgba(var(--accent-rgb), 0.15);
}
.tag-success {
  background: rgba(var(--accent-secondary-rgb), 0.08);
  color: var(--accent-secondary);
  border-color: rgba(var(--accent-secondary-rgb), 0.15);
}
.tag-warm {
  background: rgba(var(--accent-warm-rgb), 0.08);
  color: var(--accent-warm);
  border-color: rgba(var(--accent-warm-rgb), 0.15);
}
```

### Chat Bubble
```css
.chat-bubble {
  max-width: 80%;
  padding: 14px 18px;
  border-radius: 18px;
  font-size: 0.9375rem;
  line-height: 1.65;
  letter-spacing: 0.01em;
}
.chat-bubble-ai {
  background: var(--surface);
  border: 1px solid var(--border);
  border-bottom-left-radius: 4px;
  color: var(--text);
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.03);
}
.chat-bubble-user {
  background: rgba(var(--accent-rgb), 0.08);
  border: 1px solid rgba(var(--accent-rgb), 0.12);
  border-bottom-right-radius: 4px;
  color: var(--text);
  margin-left: auto;
}
```

### Progress Bar
```css
.progress-bar {
  width: 100%;
  height: 4px;
  background: var(--border);
  border-radius: 999px;
  overflow: hidden;
}
.progress-bar-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--accent), var(--accent-warm));
  border-radius: 999px;
  transition: width 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}
```

## 5. Layout Principles

**Container:**
- Max width: 1200px
- Padding: 24px (mobile) / 32px (desktop)
- Narrow variant (text-heavy): 720px

**Spacing Scale:**
- Section padding: 96px 0 (desktop) / 64px 0 (mobile)
- Component gap: 24px
- Card internal padding: 24px

**Grid:**
```css
.grid {
  display: grid;
  gap: 24px;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
}
.grid-2 {
  display: grid;
  gap: 24px;
  grid-template-columns: repeat(2, 1fr);
}
.grid-3 {
  display: grid;
  gap: 24px;
  grid-template-columns: repeat(3, 1fr);
}
@media (max-width: 768px) {
  .grid-2, .grid-3 {
    grid-template-columns: 1fr;
  }
}
```

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat | 无阴影 | 页面背景、纯文字区域 |
| Subtle | 0 1px 3px rgba(0,0,0,0.04) | 卡片默认态 |
| Elevated | 0 4px 20px rgba(0,0,0,0.06) | 卡片 hover、重点内容 |
| Modal | 0 8px 40px rgba(0,0,0,0.1) + backdrop blur | 模态框、overlay |

## 7. Animation & Interaction

**Motion Philosophy**: 温暖优雅，柔和的入场和过渡，像翻书一样自然
**Tier**: L2

### Dependencies
```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/ScrollTrigger.min.js"></script>
```

### Base Setup
```js
gsap.registerPlugin(ScrollTrigger);
```

### Entrance Animation
```css
@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}
.reveal {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.7s cubic-bezier(0.16, 1, 0.3, 1),
              transform 0.7s cubic-bezier(0.16, 1, 0.3, 1);
}
.reveal.in-view {
  opacity: 1;
  transform: translateY(0);
}
```

### Scroll Behavior
```js
function initScrollReveal() {
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('in-view');
        obs.unobserve(e.target);
      }
    });
  }, { threshold: 0.15 });
  document.querySelectorAll('.reveal').forEach(el => obs.observe(el));
}

function initStaggerReveal() {
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (!e.isIntersecting) return;
      const children = e.target.children;
      Array.from(children).forEach((child, i) => {
        child.style.transitionDelay = `${Math.min(i * 0.1, 0.6)}s`;
      });
      e.target.classList.add('in-view');
      obs.unobserve(e.target);
    });
  }, { threshold: 0.15 });
  document.querySelectorAll('.stagger-reveal').forEach(el => obs.observe(el));
}
```

### Hover & Focus States
```css
.card-lift {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.card-lift:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.06);
}
```

### Special Effects — Hero Background (Warm Gradient Flow)
```css
.hero-bg {
  position: absolute;
  inset: 0;
  overflow: hidden;
  z-index: 0;
}
.hero-bg::before {
  content: '';
  position: absolute;
  width: 150%;
  height: 150%;
  top: -25%;
  left: -25%;
  background: 
    radial-gradient(ellipse at 20% 50%, rgba(var(--accent-rgb), 0.06) 0%, transparent 50%),
    radial-gradient(ellipse at 80% 50%, rgba(var(--accent-warm-rgb), 0.05) 0%, transparent 50%),
    radial-gradient(ellipse at 50% 80%, rgba(var(--accent-secondary-rgb), 0.04) 0%, transparent 50%);
  animation: warmFloat 25s ease-in-out infinite;
}
@keyframes warmFloat {
  0%, 100% { transform: translate(0, 0) rotate(0deg); }
  25% { transform: translate(1.5%, -1%) rotate(0.5deg); }
  50% { transform: translate(-1%, 1.5%) rotate(-0.3deg); }
  75% { transform: translate(0.5%, -1.5%) rotate(0.3deg); }
}
```

### Special Effects — SpotlightCard (Warm)
```css
.spotlight-card {
  position: relative;
  overflow: hidden;
}
.spotlight-card::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(
    600px circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
    rgba(var(--accent-rgb), 0.05),
    transparent 40%
  );
  opacity: 0;
  transition: opacity 0.3s ease;
  z-index: 1;
  pointer-events: none;
}
.spotlight-card:hover::before {
  opacity: 1;
}
```

### Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
  .reveal {
    opacity: 1;
    transform: none;
  }
}
```

## 8. Do's and Don'ts

### Do
- 使用暖色赭石作为品牌色，营造安全感和信任感
- 用柔和的阴影层次营造纸质感深度
- 保持暖色背景下的高对比度文字可读性
- 中文内容使用 Noto Sans SC / Noto Serif SC，确保中英混排美观
- 交互元素提供清晰的 hover/focus 反馈
- 用 Playfair Display 衬线标题增添编辑感和品质感
- 保持足够的行高（中文 ≥ 1.7）和字距
- 卡片使用 16px 圆角，按钮使用 12px 圆角

### Don't
- ❌ 禁止在移动元素上使用 filter: blur()（性能杀手）
- ❌ 禁止大面积冷灰背景（破坏温暖感）
- ❌ 禁止在正文段落使用渐变文字或 text-shadow
- ❌ 禁止使用 emoji 作为图标
- ❌ 禁止硬编码 hex 颜色值，必须使用 CSS 变量
- ❌ 禁止使用纯色块作为图片占位
- ❌ 禁止在同一页面使用超过 2 个重背景效果
- ❌ 禁止忽略 prefers-reduced-motion 降级

## 9. Responsive Behavior

**Breakpoints:**
| Name | Width | Key Changes |
|------|-------|-------------|
| Desktop | > 1024px | 多列网格、完整导航、大字号 Hero |
| Tablet | 768px - 1024px | 2列网格、简化导航 |
| Mobile | < 768px | 单列、汉堡菜单、缩小字号和间距 |

**Touch Targets:** minimum 44×44px
**Collapsing Strategy:** 导航在移动端折叠为汉堡菜单；多列网格降为单列；Hero 字号缩小 30%

```css
@media (max-width: 768px) {
  :root {
    font-size: 15px;
  }
  .hero-h1 {
    font-size: 2.25rem;
  }
  .section-h2 {
    font-size: 1.5rem;
  }
  .section-padding {
    padding: 48px 0;
  }
  .container {
    padding: 0 20px;
  }
  .grid-2, .grid-3 {
    grid-template-columns: 1fr;
  }
  .chat-bubble {
    max-width: 90%;
  }
}
```
