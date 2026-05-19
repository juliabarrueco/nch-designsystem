# NCH Design System — Complete Documentation

> **Version:** V2 (May 2026)
> **Brand:** Nocodehackers (NCH) — Spanish-language community and training platform for no-code and AI builders.
> **Source:** NCH brand system por lovable.fig (Figma) + manual de marca + KMR Waldenburg type family (Kimera Type).

---

## Table of Contents

1. [Brand Overview](#1-brand-overview)
2. [Colors](#2-colors)
3. [Typography](#3-typography)
4. [Spacing & Layout](#4-spacing--layout)
5. [Corner Radii](#5-corner-radii)
6. [Borders & Hairlines](#6-borders--hairlines)
7. [Shadows & Elevation](#7-shadows--elevation)
8. [Animation & Interaction States](#8-animation--interaction-states)
9. [Iconography](#9-iconography)
10. [Components](#10-components)
11. [Logo & Brand Assets](#11-logo--brand-assets)
12. [Content & Voice Guidelines](#12-content--voice-guidelines)
13. [CSS Token Reference](#13-css-token-reference)
14. [File Index](#14-file-index)

---

## 1. Brand Overview

NCH (Nocodehackers) is a Spanish-language community for builders working with no-code and AI-assisted tools (Lovable, Framer, Claude, etc.). The visual identity is:

- **Deliberately monochrome** — black + off-white dominate ~90% of all surfaces.
- **Single accent signal** — electric lima green `#CCFF48`, restricted to urgency/conversion actions only.
- **One typeface** — KMR Waldenburg across every surface, from 88px display to 8px micro labels.
- **Low decoration** — no gradients, no grain, no textures, no drop shadows. Cards rely on background contrast and hairlines.
- **Flat and solid** — backgrounds are always solid color, never gradient or blurred.

---

## 2. Colors

### 2.1 Core Palette

The black-and-white core covers ≈90% of all pixels.

| Token | CSS Variable | Hex | Usage |
|---|---|---|---|
| Black | `--nch-black` | `#000000` | Primary foreground, button backgrounds, fills |
| Soft Black | `--nch-black-soft` | `#4B4B4B` | Muted / secondary text |
| White | `--nch-white` | `#FFFFFF` | Primary background, card backgrounds |
| Border (dark) | `--nch-border` | `#2B2B2B` | Dark borders on chips/cards |
| Border (light) | `--nch-border-soft` | `#F2F2F2` | Universal hairline (1px) borders |
| Grey overlay | `--nch-grey-40` | `rgba(0,0,0,0.40)` | Overlay swatch |

### 2.2 Backgrounds

Only two official background colors exist.

| Token | CSS Variable | Hex | Usage |
|---|---|---|---|
| Default BG | `--nch-bg-default` | `#FFFFFF` | Page background ("Aire") |
| Secondary BG | `--nch-bg-grey` | `#F2F2F2` | Cards, secondary sections ("Tarjetas, que deje respirar") |
| Cream | `--nch-bg-cream` | `#F1EFEE` | Icon tile fill **only** — never as a page/section background |

**Rules:**
- Backgrounds are always solid, never gradient.
- No imagery as full-bleed backgrounds. Images are always contained inside cards.
- No textures, grain, or patterns.

### 2.3 Accent Color

| Token | CSS Variable | Hex | Usage |
|---|---|---|---|
| Lima | `--nch-green-light` / `--accent` | `#CCFF48` | **RESTRICTED** — urgency & conversion only |

⚠️ **USO RESTRINGIDO.** The lima green is exclusively for:
- Closing enrollment / limited spots
- Selection processes
- Final payment buttons
- Hover state on cards (subject to same restriction)

**PROHIBITED** as a decorative background, casual accent, or general-purpose highlight.

### 2.4 Extended Palette

Any of these can fill a card or chip — choose **one per surface**, never combine.

| Token | CSS Variable | Hex | Name |
|---|---|---|---|
| Purple Dark | `--nch-purple-dark` | `#43015D` | Morado oscuro |
| Purple Light | `--nch-purple-light` | `#CD71DA` | Morado claro |
| Violet | `--nch-violet` | `#533AFD` | Violeta |
| Blue | `--nch-blue-dark` | `#3576F6` | Azul |
| Blue Deep | `--nch-blue` | `#0524A8` | Azul profundo |
| Pink | `--nch-pink-light` | `#F3BEEF` | Rosa |
| Orange | `--nch-orange` | `#F09000` | Naranja |
| Green Mid | `--nch-green-mid` | `#00BA7B` | Verde medio |

### 2.5 Semantic Colors by Vertical

Each product vertical has its own background + tag accent.

| Vertical | Background | CSS Variable | Tag Accent | CSS Variable |
|---|---|---|---|---|
| Vibe Code | `#FAE5F8` (rosa) | `--sem-vibe-code` | `#43015E` (morado oscuro) | `--tag-vibe-code` |
| Web Dev | `#F2F6FF` (azul claro) | `--sem-web-dev` | `#3576F6` (azul) | `--tag-web-dev` |
| Apps | `#F1F0E4` (beige) | `--sem-apps` | `#F09000` (naranja) | `--tag-apps` |
| Automatizaciones | `#FAE5F8` (rosa) | `--sem-automate` | `#CD71DA` (morado claro) | `--tag-automate` |
| Operaciones | `#CCF2E4` (mint) | `--sem-ops` | `#00744D` (teal oscuro) | `--tag-ops` |

### 2.6 Semantic Foreground / Background Aliases

| Token | CSS Variable | Resolves To |
|---|---|---|
| Primary fg | `--fg-1` | `--nch-black` (`#000000`) |
| Secondary fg | `--fg-2` | `--nch-black-soft` (`#4B4B4B`) |
| Muted fg | `--fg-muted` | `rgba(0,0,0,0.6)` |
| FG on accent | `--fg-on-accent` | `--nch-black` |
| FG on dark | `--fg-on-dark` | `--nch-white` |
| Primary bg | `--bg-1` | `--nch-white` |
| Secondary bg | `--bg-2` | `--nch-bg-grey` |
| Card bg | `--bg-card` | `--nch-bg-grey` |
| Inverse bg | `--bg-inverse` | `--nch-black` |
| Accent | `--accent` | `--nch-green-light` (restricted) |
| Hairline | `--hairline` | `--nch-border-soft` |

---

## 3. Typography

### 3.1 Typeface

**KMR Waldenburg** (Kimera Type) — a contemporary humanist sans-serif. This is the **only** typeface in the system. Used for everything: display, body, labels, buttons, tags.

**Available families:**

| CSS Variable | Family Name | Widths |
|---|---|---|
| `--font-sans` | KMR Waldenburg | Default (10 weights: 100–900) |
| `--font-cond` | KMR Waldenburg Cond | Condensed (400, 700, 900) |
| `--font-ext` | KMR Waldenburg Ext | Extended (400, 700, 900, 950) |
| `--font-mono` | System monospace | Fallback only |

**Weights available (default width):**

| Weight | Name | File |
|---|---|---|
| 100 | Thin | KMRWaldenburg-Thin.woff2 |
| 300 | Light | KMRWaldenburg-Light.woff2 |
| 350 | Book | KMRWaldenburg-Book.woff2 |
| 400 | Regular | KMRWaldenburg-Regular.woff2 |
| 400 italic | Italic | KMRWaldenburg-Italic.woff2 |
| 500 | Medium | KMRWaldenburg-Medium.woff2 |
| 700 | Bold | KMRWaldenburg-Bold.woff2 |
| 700 italic | Bold Italic | KMRWaldenburg-BoldItalic.woff2 |
| 800 | Heavy | KMRWaldenburg-Heavy.woff2 |
| 900 | Black | KMRWaldenburg-Black.woff2 |

**Additional width variants:**

| Family | Weights Available |
|---|---|
| Condensed | 400, 700 (Bold), 900 (Black) |
| Semi Condensed | 400, 700 (Bold) |
| Semi Extended | 400, 700 (Bold), 900 (Black) |
| Extended | 400, 700 (Bold), 900 (Black), 950 (Heavy) |

### 3.2 Type Scale (Desktop)

| Level | CSS Variable | Size | Line Height | Letter Spacing | Notes |
|---|---|---|---|---|---|
| Heading XXL | `--fs-h-xxl` | 88px | 110% | -3px | Hero / display. Largest in system. |
| Heading XL | `--fs-h-xl` | 48px | 110% | -1px | Page titles (maps to H1) |
| Heading L | `--fs-h-l` | 32px | 110% | -0.5px | Section titles (maps to H2) |
| Heading M | `--fs-h-m` | 24px | 110% | — | Card titles (maps to H3) |
| Body L | `--fs-body-l` | 18px | 110% | — | Lead paragraphs |
| Body M | `--fs-body` | 14px | 110% | — | Default body text |
| Label | `--fs-label` | 12px | 100% | — | Labels, captions |
| Label XS | `--fs-label-xs` | 8px | 100% | — | "Usar lo menos posible" |

### 3.3 Type Scale (Mobile)

| Level | CSS Variable | Size |
|---|---|---|
| Display | `--fs-display-m` | 56px |
| H1 | `--fs-h1-m` | 36px |
| H2 | `--fs-h2-m` | 28px |
| H3 | `--fs-h3-m` | 22px |

### 3.4 Line Height & Tracking

| Token | CSS Variable | Value |
|---|---|---|
| Tight (default) | `--leading-tight` | 1.1 (110%) |
| Flat (labels) | `--leading-flat` | 1.0 (100%) |
| Tight tracking | `--tracking-tight` | -0.02em |
| Display tracking | `--tracking-display` | -3px |

### 3.5 Weight Rules

- **Regular (400)** is the default weight for almost everything.
- **Bold is PROHIBITED in headings.** "No usar negritas" (manual de marca).
- **Bold (700) is allowed ONLY** in body/paragraph text to emphasize a word or phrase.
- Medium (500) appears in the Header component for the brand wordmark.

### 3.6 CSS Classes

```css
.display, .nch-display   → 88px, -3px tracking
h1, .nch-h1, .heading-xl → 48px, -1px tracking
h2, .nch-h2, .heading-l  → 32px, -0.5px tracking
h3, .nch-h3, .heading-m  → 24px
p, .nch-body              → 14px
.body-l                   → 18px, color: --fg-2
.label, .nch-label        → 12px, line-height: 1.0
.label-xs                 → 8px, line-height: 1.0
```

---

## 4. Spacing & Layout

### 4.1 Spacing Tokens

| Token | CSS Variable | Desktop | Mobile |
|---|---|---|---|
| Section gap | `--space-section-d` / `--space-section-m` | 80px | 80px |
| Block gap | `--space-block-d` / `--space-block-m` | 56px | 40px |

### 4.2 Layout Dimensions

| Property | Value |
|---|---|
| Desktop frame width | 1056px (≈1024 + 32px scroll gutter) |
| Inner content width | 896px, centered |
| Side padding | 80px |
| Vertical section gap | 80px |
| Vertical block gap (desktop) | 56px |
| Vertical block gap (mobile) | 40px |

### 4.3 Page Header Pattern

The standard section header follows this order, all flush left:

1. **Tag chip** — small label (e.g. `<TagChip variant="grey" upper>SECCIÓN</TagChip>`)
2. **Title** — 48px Heading XL (or 88px Heading XXL on hero)
3. **Description** — 18px Body L, color `--fg-2`

---

## 5. Corner Radii

| Element | CSS Variable | Value |
|---|---|---|
| Tag / Chip | `--radius-chip` | 8px |
| Button | `--radius-btn` | 8px |
| Card (all sizes) | `--radius-card` | 24px |
| Card S (alias) | `--radius-card-s` | 24px |
| Card L (alias) | `--radius-card-l` | 24px |
| Icon tile | `--radius-icon-tile` | 12px |
| Icon pill / round | — | 999px |
| Banner button (aletas) | — | 100px (pill) |

**Rule:** All cards use 24px radius. This is unified per the manual de marca — no exceptions.

---

## 6. Borders & Hairlines

| Type | Value | Usage |
|---|---|---|
| Light hairline | `1px solid #F2F2F2` | Universal section/card separator |
| Dark hairline | `1px solid #2B2B2B` | Dark variant, used in dark contexts |
| Hairline width token | `--hairline-w` | `1px` |

**Rules:**
- No double borders, no thick borders.
- When a card needs more visual weight, use a filled background instead of a heavier border.
- The Figma's `1px dashed #9747FF` is an annotation-only outline — never ship it.

---

## 7. Shadows & Elevation

| Token | CSS Variable | Value |
|---|---|---|
| Card shadow | `--shadow-card` | `0 1px 0 rgba(0,0,0,0.04), 0 8px 24px rgba(0,0,0,0.04)` |

**Rules:**
- The source Figma defines **no drop shadows.** Cards rely on background contrast and hairlines.
- The soft shadow token is only used when a card is detached from a contrasting background (e.g. in the UI kit). Flag any other usage as a deviation.
- No backdrop-blur. No frosted glass.

---

## 8. Animation & Interaction States

### 8.1 General Animation Rules

- **Restrained.** 150–250ms transitions, `ease-out`.
- Opacity + tiny transforms only. No bounces, no spring physics.
- No specific easings defined in the source.

### 8.2 Hover States

| Element | Behavior |
|---|---|
| Cards | Swap background to `#CCFF48`, shrink slightly, tilt ~3° (`rotate(3deg) scale(0.98)`) |
| Primary button | Label + icon color shifts to accent (`#CCFF48`), background stays black |
| Secondary button | Inverts — black bg with white text |
| Links | Underline stays; opacity drops. Color remains black. |

### 8.3 Press States

| Element | Behavior |
|---|---|
| Buttons | `scale(0.98)` + additional opacity step. No fill change. |

### 8.4 Transparency

- `rgba(0,0,0,0.4)` — overlay swatch only.
- `opacity: 0.7` — body lead paragraphs.
- No glass/frosted treatments.

---

## 9. Iconography

### 9.1 System

Primary library: **[Meteoricons](https://meteoricons.com)** (free, open, monoline outline, 1.5px strokes).
Fallback: **Lucide** (matching stroke weight).

### 9.2 Bundled Icons

Located in `assets/icons/`:

**Utility icons:**
- `play-arrow.svg` — video/media play
- `heart.svg` — community/favorite
- `paper-plane.svg` — send/share
- `language.svg` — language selector

**Social/Instagram template icons:**
- `instagram.svg`, `notifications.svg`, `home.svg`, `camera.svg`, `gallery.svg`
- `text.svg`, `filters.svg`, `like.svg`, `note.svg`, `music.svg`
- `star.svg`, `star-2.svg`, `star-3.svg`, `star-soft.svg`
- `music-image.svg`, `union.svg`, `vector.svg`

### 9.3 Icon Style Rules

| Property | Value |
|---|---|
| Default size | 24×24px |
| Inline size | 16×16px |
| Emphasis size | 32×32px |
| Stroke width | 1.25px (occasionally 1px) |
| Color | Solid black `#000` on light bg; inverted on dark; black on accent |
| Style | Stroke-only, outline. No gradients, no two-tone, no fills. |
| Filled variant | Reserved for strongly-active states (e.g. like-when-pressed) |

### 9.4 Icon Containers

| Container | Size | Background | Radius |
|---|---|---|---|
| Cream tile | 48px | `#F1EFEE` | 12px |
| Accent pill | 64px | `#CCFF48` | 999px |
| Black pill | 64px | `#000000` | 999px |
| White tile | 48px | `#FFFFFF` + hairline | 12px |

### 9.5 Prohibitions

- No unicode emoji in product copy.
- No unicode glyph icons (→ ★ ♥) on product surfaces — use SVGs.
- No PNG icons.

---

## 10. Components

### 10.1 Buttons

**CSS class:** `.nch-btn`

**Specs:** padding `16px 32px` · gap `8px` (with icon) · font `14px / 110%` · radius `8px`.

| Variant | Class | Background | Text | Border | Hover |
|---|---|---|---|---|---|
| Primary | `.nch-btn` | `#000000` | `#FFFFFF` | `1px solid #000` | Text shifts to `#CCFF48` |
| Secondary | `.nch-btn--secondary` | `#FFFFFF` | `#000000` | `1px solid #000` | Inverts to black bg / white text |
| Banner/Aletas | `.nch-btn--banner` | `#CCFF48` | `#000000` | `#CCFF48` | `opacity: 0.9` — **RESTRICTED: urgency/conversion only** |

**Rules:**
- Never pill-shaped, except the banner/aletas variant (100px radius).
- Press state: `scale(0.98)` for all variants.
- Font weight: 400 (Regular). Never bold.

### 10.2 Cards

**All cards use 24px radius** (unified per manual de marca).

| Variant | Class | Background | Border | Padding | Inner Gap |
|---|---|---|---|---|---|
| Large | `.nch-card-l` | `#F2F2F2` | none | 40px | 24px |
| Small | `.nch-card-s` | `#FFFFFF` | `1px solid #F2F2F2` | 32px | 24px |
| Hover | `.nch-card-hover` | `#CCFF48` | none | 24px | 24px |

**Hover card behavior:** `transform: rotate(3deg) scale(0.98)` on hover, with `250ms ease` transition.

**React component props:**
```
<Card size="L|S|M">  — Large (grey), Small/Medium (white + hairline)
<HoverCard>           — Auto-tilts on hover with lime accent
```

### 10.3 Tag Chips

**CSS class:** `.nch-tag`

**Specs:** padding `8px 16px` · gap `8px` · font `12px / 100%` · radius `8px`.

| Variant | Background | Text |
|---|---|---|
| Accent | `#CCFF48` | `#000000` |
| Grey | `#F2F2F2` | `#000000` |
| Dark | `#000000` | `#CCFF48` |

**Casing rules:**
- Section markers: `UPPERCASE` with `letter-spacing: 0.04em`
- Category labels: `Capitalized`
- All others: sentence case

**React component:**
```
<TagChip variant="accent|grey|dark" upper={true|false}>
```

### 10.4 Icon Tiles

| Variant | Size | Background | Radius |
|---|---|---|---|
| Cream | 48px | `#F1EFEE` | 12px |
| Accent | 64px | `#CCFF48` | 999px (pill) |
| Black | 64px | `#000000` | 999px (pill) |
| White | 48px | `#FFFFFF` + hairline | 12px |

**React component:**
```
<IconTile src="path/to/icon.svg" size={48} variant="cream|accent|black|white" />
```

Inner icon scales to 45% of the tile size.

### 10.5 Header (Navigation)

- Sticky, top-anchored, `z-index: 10`
- Semi-transparent background: `rgba(255,255,255,0.92)` with `backdrop-filter: saturate(140%) blur(8px)`
- Bottom border: `1px solid var(--hairline)`
- Content: logo mark (22px height) + brand wordmark (500 weight, 16px) + nav links + primary CTA button
- Max width: 1056px, centered, 80px side padding
- Nav links: 14px, black, `opacity: 0.85`

### 10.6 Hero Section

- Padding: 120px top, 80px bottom
- Tag chip → 88px display headline (-3px tracking) → 18px lead paragraph (color `--fg-2`) → button group → social proof stats
- Max headline width: 880px
- Max description width: 560px

### 10.7 Feature Grid

- 3-column grid with 24px gap
- Each card: `<HoverCard>` containing `<IconTile>` + heading (24px, weight 500) + body text (14px)
- Section header: Tag chip → 48px heading

### 10.8 Testimonial Card

- Uses `<Card size="L">` (grey background, 40px padding)
- Quote text: 32px, -0.5px tracking
- Attribution: 40px avatar circle + name (14px) + role (12px, `--fg-2`)

### 10.9 Email Signup

- Black card with white text
- Tag chip (accent on dark) → 48px heading → email input (pill-shaped, 100px radius) + secondary button
- Success state: switches to accent (`#CCFF48`) background

### 10.10 Footer

- Black background (`--nch-black`), white text
- Logo mark (inverted) + description
- 3-column link grid: uppercase category labels (12px, 50% opacity) + link items (14px)
- Bottom bar: copyright + language selector + legal links, separated by `1px solid rgba(255,255,255,0.1)`

---

## 11. Logo & Brand Assets

### 11.1 Files

| Asset | Path | Description |
|---|---|---|
| Full wordmark | `assets/nch-logo.svg` | "Nocodehackers" wordmark + glyph |
| Glyph only | `assets/logo-mark.svg` | 4-piece "N" mark, used in header + footer |
| Original upload | `uploads/NCH logo.svg` | Canonical source file |

### 11.2 Usage

- Header: glyph at 22px height + "nocodehackers" text (500 weight, 16px, -0.02em tracking)
- Footer: glyph at 28px height, `filter: invert(1)` on dark background
- No other logo treatments defined in the source.

---

## 12. Content & Voice Guidelines

### 12.1 Language

Spanish (Castilian). Mixed Spanish/English is normal — technical nouns stay in English (e.g. "Heading XL", "Tags", "Cards", "Tools icons").

### 12.2 Tone

Plain, instructional, lowercase-leaning. The brand talks to its audience as peers, not customers. Annotations are minimal and matter-of-fact.

### 12.3 Casing Rules

| Context | Casing | Example |
|---|---|---|
| Display headlines | Title case | "Para Instagram" |
| Tag/chip section markers | UPPERCASE | "DESKTOP", "BOTÓN" |
| Category chips | Capitalized | "Components", "Icons" |
| Everything else | Sentence case | "Parrafos grandes" |

### 12.4 Numbers & Units

Always with explicit units, separated by a space and slash: `48px / 110% line-height`.

### 12.5 Prohibitions

- No unicode emoji in product copy.
- No decorative use of the lima accent.
- No bold in headings.
- No gradients, textures, or decorative backgrounds.

---

## 13. CSS Token Reference

### All Custom Properties

```
/* Colors - Core */
--nch-black:        #000000
--nch-black-soft:   #4B4B4B
--nch-white:        #FFFFFF
--nch-border:       #2B2B2B
--nch-border-soft:  #F2F2F2
--nch-grey-40:      rgba(0,0,0,0.40)

/* Colors - Palette */
--nch-purple-dark:  #43015D
--nch-purple-light: #CD71DA
--nch-violet:       #533AFD
--nch-blue-dark:    #3576F6
--nch-blue:         #0524A8
--nch-pink-light:   #F3BEEF
--nch-green-light:  #CCFF48
--nch-green-mid:    #00BA7B
--nch-orange:       #F09000

/* Colors - Backgrounds */
--nch-bg-default:   #FFFFFF
--nch-bg-grey:      #F2F2F2
--nch-bg-cream:     #F1EFEE

/* Colors - Semantic Verticals */
--sem-vibe-code:    #FAE5F8
--sem-web-dev:      #F2F6FF
--sem-apps:         #F1F0E4
--sem-automate:     #FAE5F8
--sem-ops:          #CCF2E4
--tag-vibe-code:    #43015E
--tag-web-dev:      #3576F6
--tag-apps:         #F09000
--tag-automate:     #CD71DA
--tag-ops:          #00744D

/* Colors - Semantic Aliases */
--fg-1:             var(--nch-black)
--fg-2:             var(--nch-black-soft)
--fg-muted:         rgba(0,0,0,0.6)
--fg-on-accent:     var(--nch-black)
--fg-on-dark:       var(--nch-white)
--bg-1:             var(--nch-white)
--bg-2:             var(--nch-bg-grey)
--bg-card:          var(--nch-bg-grey)
--bg-inverse:       var(--nch-black)
--accent:           var(--nch-green-light)
--accent-hover:     var(--nch-green-light)
--hairline:         var(--nch-border-soft)

/* Typography - Families */
--font-sans:        "KMR Waldenburg", "Helvetica Neue", Arial, sans-serif
--font-cond:        "KMR Waldenburg Cond", var(--font-sans)
--font-ext:         "KMR Waldenburg Ext", var(--font-sans)
--font-mono:        ui-monospace, "SF Mono", Menlo, Consolas, monospace

/* Typography - Scale (Desktop) */
--fs-h-xxl:         88px
--fs-h-xl:          48px
--fs-h-l:           32px
--fs-h-m:           24px
--fs-body-l:        18px
--fs-body:          14px
--fs-label:         12px
--fs-label-xs:      8px

/* Typography - Scale (Mobile) */
--fs-display-m:     56px
--fs-h1-m:          36px
--fs-h2-m:          28px
--fs-h3-m:          22px

/* Typography - Legacy Aliases */
--fs-display:       var(--fs-h-xxl)
--fs-h1:            var(--fs-h-xl)
--fs-h2:            var(--fs-h-l)
--fs-h3:            var(--fs-h-m)

/* Typography - Rhythm */
--leading-tight:    1.1
--leading-flat:     1.0
--tracking-tight:   -0.02em
--tracking-display: -3px

/* Layout - Radii */
--radius-chip:      8px
--radius-btn:       8px
--radius-card:      24px
--radius-card-s:    24px
--radius-card-l:    24px
--radius-icon-tile: 12px

/* Layout - Spacing */
--space-section-d:  80px
--space-section-m:  80px
--space-block-d:    56px
--space-block-m:    40px

/* Layout - Misc */
--shadow-card:      0 1px 0 rgba(0,0,0,0.04), 0 8px 24px rgba(0,0,0,0.04)
--hairline-w:       1px
```

---

## 14. File Index

```
colors_and_type.css                  — Design tokens (CSS vars), @font-face, base classes
assets/
  nch-logo.svg                       — Full wordmark (Nocodehackers + glyph)
  logo-mark.svg                      — Glyph only (4-piece "N" mark)
  icons/                             — Extracted Figma icons (21 SVGs)
    play-arrow.svg, heart.svg, paper-plane.svg, language.svg,
    instagram.svg, notifications.svg, home.svg, camera.svg,
    gallery.svg, text.svg, filters.svg, like.svg, note.svg,
    music.svg, music-image.svg, star.svg, star-2.svg, star-3.svg,
    star-soft.svg, union.svg, vector.svg
fonts/                               — KMR Waldenburg WOFF2 (22 files)
  10 weights (Thin→Black) + 12 width cuts (Cond/SemiCond/SemiExt/Ext)
preview/                             — Design System tab cards (HTML per concept)
ui_kits/
  community-site/                    — NCH community/landing site UI kit
    index.html                       — Full landing page demo
    Button.jsx                       — Primary / Secondary button
    Card.jsx                         — Large, Small, and HoverCard
    TagChip.jsx                      — Tag chip with variant support
    IconTile.jsx                     — Icon tile (cream/accent/black/white)
    Header.jsx                       — Sticky nav with logo + CTA
    Hero.jsx                         — Display headline hero section
    FeatureGrid.jsx                  — 3-column feature block
    TestimonialCard.jsx              — Quote card
    EmailSignup.jsx                  — Email capture CTA
    Footer.jsx                       — Black footer with link grid
```
