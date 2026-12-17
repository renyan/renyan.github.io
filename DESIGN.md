# Design System — RenYan.org Core Studio

## Product Context

- **What this is:** Personal product hub for RenYan — a developer's collection of programming tutorials, AI tools, and knowledge projects.
- **Who it's for:** Developers, learners, and tech enthusiasts exploring RenYan's products.
- **Space/industry:** Developer education, AI tools, knowledge management.
- **Project type:** Personal product hub / portfolio landing page.

## Design Philosophy

**Core Studio** — a developer's workspace aesthetic. Think terminal meets design studio: dark, focused, precise. Every element earns its place. No decoration for decoration's sake. The screen should feel like a well-configured development environment — monospace accents, clean grid, intentional color use.

**Key principle:** Each product category gets its own accent color. The palette is categorical, not decorative. Color communicates *what* this is, not *how it feels*.

## Aesthetic Direction

- **Direction:** Terminal Studio — clean dark workspace with monospace accents
- **Decoration level:** Minimal — typography and color do all the work
- **Mood:** Focused, precise, developer-native. A workspace, not a marketing site.
- **Reference sites:** Vercel, Linear, Raycast — dark, minimal, product-forward.

## Typography

- **Display/Hero:** Fira Code — monospace with character, signals "developer workspace"
- **Body:** Inter — clean, legible, pairs well with monospace
- **Code/Data:** Fira Code (same as display, reinforces the aesthetic)
- **Loading:** Google Fonts — Fira Code (400, 700), Inter (400, 500)
- **Scale:** 
  - Hero: 3.5rem (56px), letter-spacing: -2px
  - Section title: 1.5rem (24px)
  - Card title: 1.25rem (20px)
  - Body: 0.9rem (14.4px), line-height: 1.6
  - Tag/Label: 0.7rem (11.2px), uppercase, letter-spacing: 1.5px

## Color System

**Approach:** Restrained — one accent per category, neutral canvas.

### CSS Variables

```css
:root {
  /* Base */
  --bg-primary: #050505;
  --bg-card: #111111;
  --bg-elevated: #1a1a1a;
  
  /* Text */
  --text-primary: #eeeeee;
  --text-secondary: #999999;
  --text-muted: #666666;
  
  /* Borders */
  --border-subtle: #222222;
  --border-hover: #333333;
  
  /* Category Accents */
  --accent-code: #00ff9d;        /* Code/Tutorials — neon green */
  --accent-ai: #a855f7;          /* AI/Agentic — purple */
  --accent-knowledge: #f59e0b;   /* Books/General — amber */
  --accent-database: #06b6d4;    /* Database/Infra — cyan */
  
  /* Semantic */
  --success: #00ff9d;
  --warning: #f59e0b;
  --error: #ef4444;
  --info: #3b82f6;
}
```

### Color Usage Rules

1. **Primary accent** (green) is reserved for the main product category (code/tutorials).
2. **Category accents** are used ONLY for: card hover borders, tags, and arrow indicators.
3. **Never use accent colors for body text** — only for labels, tags, and interactive hints.
4. **Cards always use --bg-card** regardless of category — color comes from border hover only.
5. **Text contrast:** --text-primary (#eee) on --bg-primary (#050505) = 18.1:1 ratio (exceeds WCAG AAA).

## Spacing

- **Base unit:** 8px
- **Density:** Comfortable — generous padding, clear hierarchy
- **Scale:** 
  - xs: 4px
  - sm: 8px
  - md: 16px
  - lg: 24px
  - xl: 32px
  - 2xl: 48px
  - 3xl: 64px
  - 4xl: 80px

## Layout

- **Approach:** Grid-disciplined with creative header treatment
- **Grid:** 
  - Desktop: 3-column (minmax(280px, 1fr))
  - Tablet: 2-column (minmax(280px, 1fr))
  - Mobile: 1-column
- **Max content width:** 1000px
- **Content padding:** 90% width with auto margins
- **Border radius:** Minimal — 4px for tags, 0 for cards (sharp edges = studio aesthetic)

## Components

### Header

- Left-aligned with 4px solid accent border-left
- Product name in Fira Code, 3.5rem, tight letter-spacing
- Dot separator (.) in accent color
- Tagline in uppercase, muted, letter-spaced

### Product Card

- Dark background (--bg-card) with 1px subtle border
- Category tag (uppercase, accent color, border)
- Product name (white, bold)
- Description (muted, 0.9rem)
- Arrow indicator (→) appears on hover, positioned bottom-right
- Hover: border color shifts to category accent, subtle translateY(-4px) lift
- No border-radius — sharp corners for studio feel

### Tag/Label

- Uppercase, letter-spaced, 0.7rem
- Border: 1px solid accent color
- Color: accent color
- Padding: 2px 8px
- Border-radius: 3px (only rounded element)

### Projects Section

Open-source engineering projects (Zenspace, boltdb-rs). Reuses `.product-card` and category accents; each project card uses its domain category (`ai`, `database`).

- Grid: `.projects-grid` — `repeat(3, 1fr)`, same gap and responsive breakpoints as `.products-grid`
- Section spacing matches `.tutorials-section` (`--space-4xl`)

### Tutorial Card

The 6 Hello language tutorials reuse the same `.product-card` component as the top-level products. This keeps the whole page visually unified.

- Class: `.product-card` + `data-category="code"` + `.product-tag`
- Same specs as the Product Card component
- All tutorial cards use the green code accent (`--accent-code`)
- Grid: `.tutorials-grid` — `repeat(3, 1fr)`, same gap and responsive breakpoints as `.products-grid`

### Footer

- Centered, muted text, minimal opacity (0.4)
- Monospace styling, uppercase, letter-spaced

## Responsive Behavior

- **Desktop (>768px):** 3-column grid, full padding
- **Tablet (600-768px):** 2-column grid
- **Mobile (<600px):** 1-column, reduced padding, smaller hero text (2.5rem)

## Accessibility

1. **Semantic HTML:** `<header>`, `<main>`, `<section>`, `<footer>` landmarks
2. **ARIA labels:** `aria-label` on main landmark for screen readers
3. **Focus styles:** Visible outline on interactive elements (cards) using accent color
4. **Color contrast:** All text meets WCAG AA (4.5:1 minimum), primary text exceeds AAA
5. **Link accessibility:** Cards are `<a>` elements with descriptive content, not empty links
6. **Skip to content:** Consider adding skip link for keyboard navigation (future enhancement)

## Expansion Rules

The design supports 4-6 product categories. When adding a new product:

1. **Assign a unique accent color** — distinct from existing greens, purples, ambers.
   - Suggested palette additions: cyan (#06b6d4), rose (#f43f5e), lime (#84cc16)
2. **Add CSS variable** following `--accent-[category]` pattern.
3. **Use consistent card structure** — tag, title, description, arrow indicator.
4. **Maintain grid rhythm** — new cards fit the existing grid without breaking layout.
5. **Category color mapping:**
   - Code/Tutorials → Green (#00ff9d)
   - AI/Agentic → Purple (#a855f7)
   - Books/Knowledge → Amber (#f59e0b)
   - Database/Infra → Cyan (#06b6d4)
   - Future: DevTools → Cyan, Creative → Rose, Data → Lime

## Decisions Log

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-07-30 | Initial design system created | Core Studio direction — terminal-workspace aesthetic |
| 2026-07-30 | Consolidated 6 tutorial cards into 1 product card | Tutorials are one product (Hello series), not 6 separate products |
| 2026-07-30 | Added 3rd product card (Hello 世界) | Future content placeholder, maintains expandable grid |
| 2026-07-30 | Per-category accent colors | Color communicates product type, not mood |
| 2026-07-30 | Added Tutorials section with 6 Hello cards | Original language tutorials displayed at page lower section, using original card + lang-tag style |
| 2026-07-30 | Unified Tutorials cards to .product-card style | Tutorials section now uses the same card component as Products for visual consistency |
| 2026-12-18 | Added boltdb-rs product card + Database category (cyan) | Open-source project alongside Zenspace, with its own category accent |
| 2026-12-18 | Added Projects section for open-source engineering projects | Zenspace and boltdb-rs moved out of Products into a dedicated section |
| 2026-12-18 | Zenspace featured as main Products intro; Projects leads with boltdb-rs | Zenspace anchors Products, boltdb-rs is the first Projects entry |
