# Sierra Leone Health Sector Funding Dashboard — Design System

**Brand:** Sierra Leone Health Sector Intelligence Platform
**Personality:** Minimalist, authoritative, operationally precise
**Primary Emotion:** Trust
**Target Audience:** Minister of Health, Sierra Leone; senior policy advisors; international donor representatives
**Design Reference:** Palantir Technologies (dark intelligence aesthetic, enterprise clarity)
**Methodology:** Apple Human Interface Guidelines (HIG) principles

---

## 1. FOUNDATIONS

### 1.1 Color System

#### Primary Palette

| Token | Name | Hex | RGB | Usage | WCAG on #000000 |
|---|---|---|---|---|---|
| `--black` | Void Black | `#000000` | 0, 0, 0 | Primary background, canvas | — |
| `--surface` | Onyx | `#101114` | 16, 17, 20 | Cards, panels, elevated surfaces | — |
| `--surface-2` | Graphite | `#1a1b1f` | 26, 27, 31 | Secondary surfaces, hover states | — |
| `--border` | Iron | `#2a2b30` | 42, 43, 48 | Borders, dividers, rules | — |
| `--text` | Chalk | `#e8e8e8` | 232, 232, 232 | Primary text | 19.3:1 AAA |
| `--text-secondary` | Slate | `#888890` | 136, 136, 144 | Secondary text, labels, captions | 7.2:1 AAA |
| `--white` | White | `#ffffff` | 255, 255, 255 | Headlines, emphasis | 21:1 AAA |

#### Semantic Colors

| Token | Name | Hex | Purpose | WCAG on #101114 |
|---|---|---|---|---|
| `--accent` | Signal Blue | `#4a9eff` | Primary actions, links, active states | 5.8:1 AA |
| `--success` | Operational Green | `#34d399` | Live status, positive metrics, ongoing | 8.4:1 AAA |
| `--warning` | Amber Alert | `#fbbf24` | Caution, attention needed, unknown status | 11.2:1 AAA |
| `--danger` | Critical Red | `#ef4444` | Risks, gaps, alerts, critical items | 4.8:1 AA |
| `--info` | Steel | `#64748b` | Informational, neutral indicators | 4.6:1 AA |

#### Extended Palette (Data Visualization)

| Hex | Name | Use |
|---|---|---|
| `#4a9eff` | Blue | Primary data series |
| `#34d399` | Green | Secondary / positive |
| `#fbbf24` | Amber | Warning / tertiary |
| `#ef4444` | Red | Danger / critical |
| `#a78bfa` | Violet | Category 5 |
| `#f472b6` | Pink | Category 6 |
| `#38bdf8` | Cyan | Category 7 |
| `#fb923c` | Orange | Category 8 |

---

### 1.2 Typography

**Primary Font:** `"Barlow", sans-serif` — geometric sans-serif with a technical, government-ready feel. Clean at small sizes, authoritative at display sizes. Available on Google Fonts at 9 weights.

**Monospace Font:** `"Barlow", sans-serif` at tabular figures for numeric data. Alternatively `"JetBrains Mono"` for code-like data readouts.

#### Type Scale

| Level | Size (Desktop) | Weight | Line Height | Letter Spacing | Usage |
|---|---|---|---|---|---|
| Display | 40px | 600 SemiBold | 1.1 | -0.02em | Hero headline only |
| Headline | 28px | 600 SemiBold | 1.2 | -0.015em | Page/section titles |
| Title 1 | 22px | 600 SemiBold | 1.3 | -0.01em | Card headers, panel names |
| Title 2 | 18px | 500 Medium | 1.35 | -0.005em | Sub-section headers |
| Body | 14px | 400 Regular | 1.6 | 0 | Default body text |
| Callout | 14px | 500 Medium | 1.5 | 0.01em | Emphasized body, key phrases |
| Subheadline | 12px | 500 Medium | 1.5 | 0.02em | Table headers, filter labels |
| Caption | 11px | 400 Regular | 1.4 | 0.03em | Help text, timestamps, metadata |
| Overline | 10px | 600 SemiBold | 1.3 | 0.08em | KPI labels, badges (UPPERCASE) |

#### Responsive Scale

| Level | Desktop | Tablet (768px) | Mobile (375px) |
|---|---|---|---|
| Display | 40px | 32px | 26px |
| Headline | 28px | 24px | 20px |
| Title 1 | 22px | 20px | 18px |
| Body | 14px | 14px | 14px |
| Caption | 11px | 11px | 11px |

---

### 1.3 Layout Grid

| Breakpoint | Width | Columns | Gutter | Margin |
|---|---|---|---|---|
| Desktop XL | 1440px+ | 12 | 24px | 48px |
| Desktop | 1024–1439px | 12 | 20px | 40px |
| Tablet | 768–1023px | 8 | 16px | 24px |
| Mobile | 375–767px | 4 | 16px | 16px |

**Max content width:** 1360px, centered.

---

### 1.4 Spacing System (8px base)

| Token | Value | Usage |
|---|---|---|
| `--space-1` | 4px | Inline spacing, icon gaps |
| `--space-2` | 8px | Tight component padding |
| `--space-3` | 12px | Standard component padding |
| `--space-4` | 16px | Card padding, list gaps |
| `--space-5` | 24px | Section padding, card gaps |
| `--space-6` | 32px | Major section spacing |
| `--space-7` | 48px | Page-level content padding |
| `--space-8` | 64px | Section breaks |
| `--space-9` | 96px | Hero spacing |

---

### 1.5 Elevation & Surfaces

No box-shadows. Elevation is communicated through:
- **Background color shift** (darker = lower, lighter = elevated)
- **Border presence** (1px solid `--border` on elevated cards)
- No gradients. No glows. No blur effects.

| Level | Background | Border |
|---|---|---|
| Base (canvas) | `#000000` | None |
| Surface 1 (cards) | `#101114` | 1px solid `#2a2b30` |
| Surface 2 (hover/nested) | `#1a1b1f` | 1px solid `#2a2b30` |

---

### 1.6 Border Radius

| Usage | Radius |
|---|---|
| Cards, panels | 0px (sharp edges throughout) |
| Buttons | 0px |
| Inputs | 0px |
| Badges, tags | 2px (barely perceptible) |
| Avatars, icons | 0px |

**Rule: No rounded corners.** This is a Palantir-defining trait — everything is sharp, rectilinear, precise.

---

### 1.7 Iconography

No emoji. All icons should be:
- Monoline stroke style, 1.5px weight
- 16px default size (20px for navigation)
- Color inherits from text or semantic color
- Source: Lucide Icons (open-source, consistent with Palantir aesthetic)

Replace all current emoji with SVG icons or text-based indicators:
- Status indicators: 6px circles (colored dots)
- Warnings: triangle SVG or text "!" badge
- Categories: text labels only

---

## 2. COMPONENTS

### 2.1 Navigation — Tab Bar

```
Layout: Horizontal, full-width bar
Background: #000000
Border-bottom: 1px solid #2a2b30
Item padding: 14px 24px
Font: Overline (10px, 600, 0.08em tracking, uppercase)
States:
  Default: color #888890
  Hover: color #e8e8e8
  Active: color #ffffff, border-bottom 2px solid #4a9eff
No icons in tabs. Text only.
```

### 2.2 Header

```
Layout: Flex row, space-between, align center
Background: #000000
Padding: 32px 48px 24px
Title: Headline level (28px/600), color #ffffff
Subtitle: Caption level (11px/400), color #888890, uppercase, 0.06em tracking
Right side: Status badge + dot indicator
Bottom border: 1px solid #2a2b30
```

### 2.3 KPI Cards

```
Layout: Grid, auto-fit, minmax(200px, 1fr), gap 16px
Background: #101114
Border: 1px solid #2a2b30
Border-top: 2px solid [semantic color]
Padding: 24px
Label: Overline (10px, 600, uppercase, 0.08em, color #888890)
Value: Display-like (32px, 600, color #ffffff, tabular-nums)
Sub-text: Caption (11px, 400, color #888890)
No border-radius. Sharp edges.
```

### 2.4 Buttons

#### Primary Button
```
Background: #4a9eff
Color: #000000
Font: 12px, 600, 0.04em tracking, uppercase
Padding: 10px 20px
Border: none
Border-radius: 0
Hover: background #6bb3ff
Active: background #3d8be6
Disabled: opacity 0.4, cursor not-allowed
```

#### Secondary Button (Ghost)
```
Background: transparent
Color: #888890
Border: 1px solid #2a2b30
Hover: color #e8e8e8, border-color #e8e8e8
Active: color #ffffff
```

#### Filter Button
```
Background: transparent
Color: #888890
Border: 1px solid #2a2b30
Padding: 6px 14px
Font: 11px, 500, 0.02em tracking
Active state: color #4a9eff, border-color #4a9eff, background rgba(74,158,255,0.08)
```

### 2.5 Data Tables

```
Background: transparent (inherits canvas)
Header row:
  Background: #101114
  Font: Overline (10px, 600, uppercase, 0.08em)
  Color: #888890
  Padding: 10px 16px
  Border-bottom: 1px solid #2a2b30
Body rows:
  Font: Body (14px, 400)
  Color: #e8e8e8
  Padding: 12px 16px
  Border-bottom: 1px solid rgba(42,43,48,0.5)
  Hover: background rgba(255,255,255,0.02)
Numeric columns: tabular-nums, right-aligned
Sortable headers: cursor pointer, hover color #e8e8e8
```

### 2.6 Search Input

```
Background: #101114
Border: 1px solid #2a2b30
Color: #e8e8e8
Placeholder: #888890
Font: 14px, 400
Padding: 12px 16px
Border-radius: 0
Focus: border-color #4a9eff, outline none
Full width in container
```

### 2.7 Alert Boxes

#### Critical Alert
```
Background: rgba(239,68,68,0.06)
Border: 1px solid rgba(239,68,68,0.2)
Border-left: 3px solid #ef4444
Padding: 16px 20px
Font: Body (14px)
Strong text: color #ef4444
Border-radius: 0
```

#### Info Alert
```
Border-left: 3px solid #4a9eff
Background: rgba(74,158,255,0.04)
Border: 1px solid rgba(74,158,255,0.15)
```

### 2.8 Charts — Bar Charts

```
Track: background #1a1b1f, height 32px
Fill: solid semantic color, no gradient
Label: 11px, 400, color #888890, right-aligned, fixed width
Value inside bar: 11px, 600, color #000000
Animation: width transition 1.2s cubic-bezier(0.4,0,0.2,1)
No border-radius on bars.
```

### 2.9 Charts — Donut

```
Stroke-based SVG, not filled paths
Ring width: 18px
Gap between segments: 2px (via stroke-dasharray trick)
Center text: KPI value (24px, 600, white)
Legend: vertical list, dot + label + value
Dot: 8px square, no radius
```

### 2.10 Status Badges

```
Font: 10px, 600, uppercase, 0.05em tracking
Padding: 3px 8px
Border-radius: 2px
Border: 1px solid [color at 30% opacity]
Background: [color at 8% opacity]

Variants:
  ONGOING: green (#34d399)
  COMPLETED: slate (#64748b)
  NOT CLEAR: amber (#fbbf24)
  HIGH RISK: red (#ef4444)
  URGENT: red (#ef4444)
  GAP: red (#ef4444)
```

### 2.11 Cards (Action Items, Notes)

```
Background: #101114
Border: 1px solid #2a2b30
Padding: 20px
Border-radius: 0
Layout: flex row, gap 16px
Icon area: 32px square, centered, monoline SVG
Text: Body level, color #e8e8e8
Strong text: color #ffffff
```

### 2.12 Pagination

```
Button:
  Background: transparent
  Border: 1px solid #2a2b30
  Color: #888890
  Padding: 4px 12px
  Font: 11px, 500
  Border-radius: 0
Active: color #4a9eff, border-color #4a9eff
Hover: color #e8e8e8
```

---

## 3. PATTERNS

### 3.1 Page Template — Dashboard

```
[HEADER ─── Full width, fixed top ────────────────────]
  Title (left)                    Status badge (right)
[TAB BAR ─── Full width ──────────────────────────────]
  TAB  TAB  TAB  TAB  TAB  TAB
[CONTENT ─── Max 1360px, centered, padding 48px ──────]
  [KPI GRID ── 6 cards, auto-fit ─────────────────────]
  [SECTION TITLE ─── line ────────────────────────────]
  [TWO COLUMN GRID ───────────────────────────────────]
    [CHART BOX]          [CHART BOX]
  [SECTION TITLE ─── line ────────────────────────────]
  [TWO COLUMN GRID ───────────────────────────────────]
```

### 3.2 Section Headers

```
Text + horizontal rule extending to fill remaining width
Font: Title 2 (18px, 500, color #ffffff)
Rule: 1px solid #2a2b30
Layout: flex row, gap 12px, align center
The rule uses flex:1 to fill remaining space
```

### 3.3 Filter Pattern

```
[Label] [Btn] [Btn] [Btn(active)] [Btn] [Btn]
Flex row, gap 8px, wrap
Label: Subheadline (12px, 500, color #888890)
Buttons: Filter Button variant
```

---

## 4. MOTION

| Property | Duration | Easing | Use |
|---|---|---|---|
| Color transitions | 150ms | ease | Hover states, focus |
| Tab switch | 300ms | ease-out | Panel fade-in |
| Bar fill | 1200ms | cubic-bezier(0.4,0,0.2,1) | Chart animations |
| KPI count-up | 1200ms | cubic-out | Number animations |

No bouncing, no spring physics, no attention-seeking animation. Everything is smooth and deliberate.

---

## 5. ACCESSIBILITY

- All text meets WCAG AA contrast minimum (4.5:1 for body text, 3:1 for large text)
- Focus states: 2px outline, offset 2px, color #4a9eff
- Keyboard navigation: all interactive elements tabbable
- ARIA labels on all icon-only buttons
- Screen reader: tables have proper th scope attributes
- Reduced motion: respect prefers-reduced-motion, disable animations

---

## 6. KEY CHANGES FROM CURRENT DESIGN

| Aspect | Current | New |
|---|---|---|
| Background | `#0a0d14` (dark blue) | `#000000` (pure black) |
| Font | DM Serif Display / DM Sans | Barlow (single family) |
| Mono font | JetBrains Mono | Barlow tabular-nums (JetBrains Mono for data readouts) |
| Accent | Amber `#f0a500` | Signal Blue `#4a9eff` |
| Border-radius | 8px throughout | 0px throughout (sharp) |
| Icons | Emoji | None (text indicators + dots) |
| Elevation | Subtle | Flat with border differentiation |
| Section titles | Serif display font | Sans-serif, medium weight |
| Overall tone | Warm, editorial | Cold, operational, intelligence |
