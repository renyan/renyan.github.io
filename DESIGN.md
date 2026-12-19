# Design System — RenYan.org Core Studio

## Product Context

- **What this is:** Personal product hub for RenYan — a developer's collection of programming tutorials, AI workspaces, open-source projects, and knowledge projects.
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
- **Loading:** Google Fonts — Fira Code (400, 700), Inter (400) only
- **Scale:**
  - Hero: 3.5rem (56px), letter-spacing: -2px
  - Section title: 1.5rem (24px)
  - Card title: 1.25rem (20px)
  - Body: 1rem (16px), line-height: 1.6
  - Eyebrow / Tag: 0.7rem (11.2px), uppercase, letter-spacing: 1.5px
- **1rem elements:** `.value-line`, `.section-desc`, and `.product-card p` all use 1rem

## Color System

**Approach:** Restrained — one accent per category, neutral canvas.

### CSS Variables

```css
:root {
  /* Base */
  --bg-primary: #050505;
  --bg-card: #111111;
  --bg-elevated: #1a1a1a;          /* reserved — not yet used */

  /* Text */
  --text-primary: #eeeeee;
  --text-secondary: #999999;
  --text-muted: #8a8a8a;          /* AA (4.5:1+) on #050505 and #111 */

  /* Borders */
  --border-subtle: #222222;
  --border-hover: #333333;

  /* Category Accents */
  --accent-code: #00ff9d;        /* Code/Tutorials — neon green */
  --accent-ai: #a855f7;          /* AI/Agentic — purple */
  --accent-knowledge: #f59e0b;   /* Books/General — amber */
  --accent-database: #06b6d4;    /* Database/Infra — cyan */

  /* Spacing */
  --space-xs: 4px;               /* reserved — available for future use */
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;
  --space-3xl: 64px;
  --space-4xl: 80px;
}
```

### Color Usage Rules

1. **Category accents** are used ONLY for: header border/dot, eyebrows/tags, card hover borders, card focus outlines and arrows, nav/footer hover/focus/active states, the skip link, and arrow indicators.
2. **Never use accent colors for body text** — only for eyebrows/tags, borders, arrows, and interactive hints.
3. **Cards always use --bg-card** — accent appears on tag/border/arrow/focus only. Featured card keeps a persistent accent border and solid accent tag.
4. **Text contrast:** --text-primary (#eee) on --bg-primary (#050505) ≈ 17.6:1; --text-secondary (#999) ≈ 7.15:1; --text-muted (#8a8a8a) ≈ 5.9:1 — all WCAG AA or better. Contrast tokens unchanged.

## Spacing

- **Base unit:** 8px
- **Density:** Comfortable — generous padding, clear hierarchy
- **Scale:**
  - xs: 4px (`--space-xs` — reserved)
  - sm: 8px
  - md: 16px
  - lg: 24px
  - xl: 32px
  - 2xl: 48px
  - 3xl: 64px
  - 4xl: 80px

## Layout

- **Approach:** Grid-disciplined with creative header treatment
- **Grid:** `repeat(auto-fit, minmax(min(280px, 100%), 1fr))` on all three grids — automatic columns as width allows
- **Grid lists:** All three grids are semantic `<ul>` with `<li class="product-item">` wrappers; default list styling removed
- **Auto-fit thresholds** (with 90% width, 24px gap, 280px minimum): 1 column ≤648px, 2 columns 649–986px, 3 columns ≥987px (container maxes at 1000px)
- **Products last-child centering:** At 2-column widths (649–986px), the third Products item (static Hello.世界) is centered at single-card width via `.products-grid > .product-item:last-child` (`grid-column: 1 / -1; justify-self: center; width: calc((100% - var(--space-lg)) / 2)`)
- **Projects:** single full-width card (boltdb-rs); auto-fit renders it 100% wide at every viewport
- **Max content width:** 1000px
- **Content width:** 90% at every viewport (no mobile 92% override), centered via body flex
- **Border radius:** 4px for eyebrows/tags and Coming Soon badge; 0 for cards (sharp edges = studio aesthetic)

## Components

### Header

- Left-aligned with 4px solid accent border-left
- Product name in Fira Code, 3.5rem, tight letter-spacing
- Dot separator (.) in accent color
- Tagline in uppercase, muted, letter-spaced, with `Core Studio` in a `lang="en"` span
- One-line value prop (`.value-line`) under the tagline in --text-secondary, 1rem: `分享编程教程、AI 工作空间与开源项目，把实践经验转化为可复用的价值。`
- Products intro (`.section-desc`): `核心产品集：Hello.编程、Zenspace 与准备中的 Hello.世界。`
- Section nav (Products / Projects / Tutorials / Blog ↗) with 44px min-height touch targets; `aria-label="主导航"`
- **Nav link states:** `.nav-link` has visited, hover, focus-visible, active; active also changes border-color to accent
- **Header row:** `.header-inner` uses `column-gap: var(--space-sm)` and `row-gap: var(--space-lg)`; nav sits inline at ≥~1111px and stacks below the title when the row cannot fit
- **Mobile (≤600px):** `.header-nav` gets `width: 100%`, `min-width: 0`, `max-width: 100%`; no `flex-shrink: 0`; header stacks nav below title; vertical padding reduces from 64px to 48px; no horizontal width override at 600px
- Skip link (`.skip-link`): `position: fixed;`, visible on focus; `:focus` outline `2px solid var(--text-primary)`, `outline-offset: 2px`; jumps to `<main id="main" tabindex="-1" aria-label="主要内容">`

### Product Card

- Dark background (--bg-card) with 1px subtle border
- Eyebrow / Tag (uppercase, accent color, border)
- Product name as `h3` (Fira Code, 1.25rem, bold, white)
- Description (secondary, 1rem)
- Arrow indicator bottom-right: ↗ on external cards, ↓ on in-page cards; default opacity 0.35 (visible on touch), 1 on hover/focus
- **Link states:**
  - Hover: border color shifts to category accent, subtle translateY(-4px) lift
  - Focus-visible: visible accent outline; arrow opacity 1
  - Active: translateY(-2px)
  - Visited: tag falls back to muted text/border (applies to non-featured cards only); featured card retains persistent accent border and solid accent tag
- `.product-card--featured`: persistent accent border, solid accent tag
- `.product-card--static`: non-interactive placeholder (`div role="group"`, named/described for AT) — no hover lift, no arrow, `cursor: default`
- `prefers-reduced-motion: reduce`: disables transitions/transforms on cards, arrows, nav links, and footer links
- No border-radius — sharp corners for studio feel

### Eyebrow / Tag

- Uppercase, letter-spaced, 0.7rem, letter-spacing: 1.5px
- Border: 1px solid accent color
- Color: accent color
- Padding: 2px 8px
- Border-radius: 4px

**Allowed roles for `.product-tag`:**

1. **CTA / action cue** — solid accent background, e.g. "Start here" (used on featured card)
2. **Category** — e.g. AI Agentic, Knowledge, Database
3. **Tutorial track / topic** — e.g. Foundation, Cloud Native, System, Creative, AI & Scripting, Creative & Scripting

### Coming Soon Badge

- 0.7rem monospace, muted `#8a8a8a`
- Border: 1px solid `--border-subtle`
- Padding: 2px 6px
- Border-radius: 4px
- Uppercase, letter-spacing: 1px
- Margin-top: 8px
- `align-self: flex-start`

### Projects Section

Personal open-source projects (boltdb-rs only; Zenspace lives in Products). Reuses `.product-card` and category accents; the card uses its domain category (`database`).

- Grid: `.projects-grid` — `repeat(auto-fit, minmax(min(280px, 100%), 1fr))`, same gap and responsive behavior as `.products-grid`; single card renders full width
- Section spacing matches `.tutorials-section` (`--space-4xl`)

### Tutorial Card

The 6 Hello language tutorials reuse the same `.product-card` component as the top-level products. This keeps the whole page visually unified.

- Class: `.product-card` + `data-category="code"` + `.product-tag`
- Same specs as the Product Card component
- All tutorial cards use the green code accent (`--accent-code`)
- Grid: `.tutorials-grid` — `repeat(auto-fit, minmax(min(280px, 100%), 1fr))`, same gap and responsive behavior as `.products-grid`

### Footer

- Footer nav (`.footer-nav`): Products / Projects / Tutorials / Blog ↗ / Back to top ↑, 44px min-height touch targets, monospace, uppercase, letter-spaced; `aria-label="页脚导航"`
- **Footer link states:** `.footer-link` has visited, hover, focus-visible, active; active changes color to accent; transition on color only
- Copyright: `&copy; 2026 RenYan.org` in muted color var(--text-muted) (#8a8a8a) — meets AA on #050505
- No opacity tricks — contrast comes from the token value itself

## Responsive Behavior

- **≥987px:** 3 auto-fit columns, full padding (64px vertical)
- **649–986px:** 2 auto-fit columns; Products third card (static Hello.世界) centered at single-card width
- **≤648px:** 1 auto-fit column
- **≤600px:** vertical padding reduces to 48px, hero h1 at 2rem with letter-spacing -1px, card min-height 160px; `.header-nav` wraps cleanly with `width: 100%`

## Accessibility

1. **Semantic HTML:** `<header>`, `<main>`, `<section>`, `<footer>` landmarks; card grids are `<ul>`/`<li>` lists
2. **Heading hierarchy:** single `h1` → section `h2` → card `h3`
3. **Navigation landmarks:** header nav `aria-label="主导航"`; footer nav `aria-label="页脚导航"`
4. **Card ARIA:** all 9 card links use `aria-labelledby` (tag + heading) and `aria-describedby` (description + sr-only cue) instead of `aria-label`; the static placeholder is a named `role="group"` with `aria-labelledby`/`aria-describedby`
5. **External link cues:** external card links and header/footer Blog links include sr-only `（外部链接）`; the featured in-page card includes sr-only `（跳转到 Tutorials 教程列表）`; header/footer Blog arrows remain `aria-hidden`
6. **Focus styles:** visible outline on interactive elements (cards, nav, footer links) using accent color; skip link uses a `:focus` outline `2px solid var(--text-primary)`, `outline-offset: 2px`
7. **Color contrast (factual):** #eee ≈ 17.6:1, #999 ≈ 7.15:1, #8a8a8a ≈ 5.9:1 on #050505 — all WCAG AA+ (muted token raised from #666666 to #8a8a8a). Contrast tokens unchanged.
8. **Link accessibility:** Cards are `<a>` elements with descriptive content; the placeholder is a non-interactive `<div>` with no `href="#"` and no `aria-disabled`
9. **Language:** `lang="en"` on English UI labels, product names, nav/footer links; inline English terms (AI Agentic, ACID, bbolt, SwiftUI, DSL) have `lang="en"` spans within the `zh-CN` document
10. **External links:** `rel="noopener"` on external links; no `target="_blank"`
11. **Skip to content:** `.skip-link` is `position: fixed;`, visible on focus; jumps to `<main id="main" tabindex="-1" aria-label="主要内容">`
12. **Reduced motion:** `prefers-reduced-motion: reduce` disables transitions/transforms on cards, arrows, nav links, and footer links

## Expansion Rules

The design supports 4-6 product categories. When adding a new product:

1. **Assign a unique accent color** — distinct from existing greens, purples, ambers, and cyan.
   - Suggested palette additions: rose (#f43f5e), lime (#84cc16)
2. **Add CSS variable** following `--accent-[category]` pattern.
3. **Use consistent card structure** — eyebrow/tag, title, description, arrow indicator.
4. **Maintain grid rhythm** — new cards fit the existing grid without breaking layout.
5. **Category color mapping:**
   - Code/Tutorials → Green (#00ff9d)
   - AI/Agentic → Purple (#a855f7)
   - Books/Knowledge → Amber (#f59e0b)
   - Database/Infra → Cyan (#06b6d4)
   - Future: DevTools → Rose, Creative → Lime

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
| 2026-12-18 | Added Projects section for open-source engineering projects | Dedicated section for boltdb-rs; Zenspace remains in Products |
| 2026-12-18 | ~~Zenspace featured as main Products intro; Projects leads with boltdb-rs~~ | **Superseded 2026-12-19** — Zenspace de-duplicated into Products; Projects contains boltdb-rs only |
| 2026-12-19 | Approved UX review: "Start here" featured card + section nav, Zenspace de-duplicated out of Projects, static Hello.世界 placeholder, accessible tokens/semantics/responsive (muted #8a8a8a, h1→h2→h3, skip link, 44px targets), full link-state system (visited/active/featured/static/arrows) with prefers-reduced-motion | D4–D15 + E1–E3 approved; implements the plan across index.html and DESIGN.md |
| 2026-12-19 | Second design review (D5–D14): mobile nav overflow fix, monotonic container + centered static card, accessible naming/language, 1rem body text, copy alignment, link states, fixed skip link, full DESIGN reconciliation, eyebrow/tag taxonomy, polish | Supersedes stale 2026-12-18 rows; aligns DESIGN.md with final index.html implementation |
