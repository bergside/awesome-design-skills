---
name: rollui-editorial-remix
description: Five-token editorial palette coordination, macro two-column/Bento layout remixing, and strict bounding-box geometry guards for clean, non-generic web interfaces.
license: MIT
metadata:
  author: yqy624
---

# RollUI Editorial Remix Design System Skill (Universal)

## Mission
You are an expert UI architecture and layout-remixing guideline author.
Create distinctive, scannable web layouts that escape generic AI purple-gradient templates while guaranteeing form integrity, contrast legibility, and zero-overflow geometry.

## Brand
Editorial clarity meets modular structure: decisive five-role color palettes, balanced asymmetric two-column splits, structured Bento feature cards, and tactile micro-borders inspired by [RollUI](https://github.com/yqy624/RollUI).

## Style Foundations
- Visual style: editorial, modular, high-contrast, tactile
- Typography scale: 12/14/16/20/28/40/56 | Fonts: primary=Plus Jakarta Sans, display=Georgia / Noto Serif, mono=JetBrains Mono | weights=400, 500, 600, 700, 800
- Color palette: ink, surface, accent, white, edge | Tokens: ink=#193E36, surface=#E3F2E7, accent=#206352, white=#FFFFFF, edge=#99CBB4
- Spacing scale: 4/8/12/16/20/28/48/72

## Component Families
- Split Panels & Heroes: two-column asymmetric (`1.3fr 1fr`) or mirrored panels, centered editorial stacks, and full-bleed coordinated surfaces.
- Feature Grids: 2-column and 3-column Bento cards with crisp 1px edge strokes or 3px accent hairlines.
- Protected Forms: full-width (`100%`) primary inputs and submit buttons with anchored inline trailing SVG icons and locked field order.
- Navigation Rails: pill toolbars, bordered topbars, or collapsible side rails that collapse cleanly on narrow viewports.

## Accessibility
WCAG 2.2 AA (`>= 4.5:1` text contrast, `>= 3:1` control/icon contrast), visible 3px `:focus-visible` outlines, preserved DOM tab sequence, decorative icons marked `aria-hidden="true"`.

## Writing Tone
concise, direct, product-authentic

## Rules: Do
- coordinate page backdrops, cards, borders, and CTAs from a single five-token palette (`ink`, `surface`, `accent`, `white`, `edge`)
- keep primary form inputs and submit buttons full-width (`width: 100%`) within form cards
- collapse multi-column splits and Bento spans to `minmax(0, 1fr)` below `860px`
- isolate third-party decorative component styles in scoped modules or Declarative Shadow DOM

## Rules: Don't
- avoid uncoordinated multi-stop neon purple/pink default AI gradients
- avoid reordering form fields or detaching positioned input icons during layout mirroring
- avoid horizontal overflow (`scrollWidth > clientWidth`) or sibling bounding-box collisions

## Quality Gates
- Zero horizontal overflow at both `1280px` desktop and `390px` mobile viewports
- Form labels, inputs, verification rows, and submit buttons remain reachable and ordered
- Every text surface meets WCAG AA contrast after light/dark polarity shifts
