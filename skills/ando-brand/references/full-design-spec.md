# Ando Brand System — Full Spec

Reference material for when the main SKILL.md isn't enough. Load this when working on complex branded outputs — multi-page documents, full campaigns, identity-heavy collateral.

## Logo — full asset inventory

All files in this plugin under `assets/logos/`:

| File | Format | Use |
|---|---|---|
| `ando-logo-red.svg` | Vector | **Default.** Scales infinitely. Use for HTML, PDFs, presentations, large print. |
| `ando-logo-black.png` | Raster | Mono black on light backgrounds (faxed forms, single-color print). |
| `ando-logo-white.png` | Raster | On dark or red backgrounds. |
| `ando-logo-kheer.png` | Raster | On Ando Red surfaces — cream "Kheer" version reads cleanly. |

## Color — primary palette (extended)

| Name | Hex | RGB | CMYK | Notes |
|---|---|---|---|---|
| **Ando Red** | `#D82B1F` | 216, 43, 31 | 0, 80, 86, 15 | Brand-defining red. Use on logo, headlines, primary buttons, critical accents. |
| **Ebony** | `#000000` | 0, 0, 0 | 0, 0, 0, 100 | Body text, high-contrast surfaces. |
| **Saffron** | `#FCB515` | 252, 181, 21 | 0, 28, 92, 1 | Warmth, secondary accent. Pair with red for energy. |
| **Kheer** | `#FFE9C5` | 255, 233, 197 | 0, 9, 23, 0 | Soft cream. Backgrounds, callouts, secondary surfaces. |
| **Tang** | `#FF6700` | 255, 103, 0 | 0, 60, 100, 0 | Energy accent. Use sparingly — too much reads as Halloween. |
| **Cloud** | `#BFBFBF` | 191, 191, 191 | — | Neutral gray. Dividers, muted UI, subtle borders. |

## Color — secondary palette

For dashboards, charts, partnership lockups, campaign differentiation. Never replaces the primary palette.

| Hex | Name |
|---|---|
| `#20FC8F` | Neon green |
| `#3737DB` | Deep blue |
| `#FF3CC7` | Magenta |
| `#991A3B` | Burgundy |
| `#00A5CF` | Sky |
| `#004C3F` | Forest |
| `#49232F` | Plum |
| `#BA550F` | Burnt orange |

## Logo don'ts (visual ref: `assets/palette-refs/logo-donts.png`)

- Don't skew, stretch, or compress.
- Don't change the color outside the primary palette.
- Don't change the layout or arrangement.
- Don't add a stroke or outline.
- Don't tweak individual letters.
- Don't add graphic assets behind or inside the logo.
- Don't recreate the logo as text.

## Logo clear space (visual ref: `assets/palette-refs/logo-clearspace.png`)

Maintain padding equal to the height of the lowercase "o" in "ando" around all four sides. No text, image, or graphic element should encroach.

## Typography (visual ref: `assets/palette-refs/typography.png`)

**Plus Jakarta Sans is the single Ando font standard.** Use it for everything. No alternates without explicit approval.

Weights available in this plugin:

```
PlusJakartaSans-Light.ttf      (300)  — long-form body, large lede display
PlusJakartaSans-Regular.ttf    (400)  — body copy, captions
PlusJakartaSans-Medium.ttf     (500)  — subheads, labels, eyebrows
PlusJakartaSans-Bold.ttf       (700)  — section headings, inline emphasis
PlusJakartaSans-ExtraBold.ttf  (800)  — hero headlines, cover titles
```

### Typographic ratios

- Body: 11pt / 1.65 line-height
- Subhead: 13pt Medium
- Section heading: 18pt Bold, letter-spacing -0.015em
- Page title: 30pt ExtraBold, letter-spacing -0.025em
- Hero / cover: 42–48pt ExtraBold, letter-spacing -0.03em

## Design principles in detail

### 1. Minimalism, not minimalism-as-aesthetic
The Japanese sense of *ma* — negative space as content. Don't fill a page because there's room. Strip until removing the next thing would break meaning, then stop.

### 2. Restraint with color
Red carries Ando. Saffron and Tang are seasoning. One accent color per surface; if you need more, you're probably designing wrong. Black-and-red is the default — color is earned, not granted.

### 3. Light, clean headers
Black ink on white, with a thin red accent rule beneath. Never heavy banners, never dark filled headers. The brand looks like clarity, not weight.

### 4. Hierarchy through scale and weight
A 42pt ExtraBold next to 11pt Regular is a more powerful hierarchy signal than a colored band or a box. Use type contrast first.

### 5. Vector first
SVG for logos, icons, illustrations. Raster only when there's no vector source. This matters for print and large-format displays.

### 6. Show your work
Real photography of real food, real riders, real kitchens — over stock imagery. Real data over invented charts. Specificity is the brand.

### 7. Africa-built confidence
Ando is from Nairobi and Kigali. The brand should feel proudly local, not "Silicon Valley with mango." Avoid generic startup tropes: gradient meshes, abstract isometric illustrations, oversaturated stock smiles.

## Output-specific templates

### Pitch deck
- Cover: ExtraBold title, red logo top-left, Kheer or white background
- Section dividers: ExtraBold red kicker + black title
- Body slides: black title (Bold), gray subhead (Medium), body in Regular, red accent line under titles
- Charts: Ando Red as primary series, Saffron for secondary, Cloud for context

### Official document (offer letter, policy, contract)
- Plus Jakarta Sans throughout
- Red Ando logo top-left of cover page only
- Ebony body, Cloud dividers
- Section headings: red eyebrow, black title, thin red rule beneath
- Callouts: Kheer background with red left-border

### Social post
- ExtraBold headline (Plus Jakarta Sans)
- Full-bleed photo OR solid Ando Red background
- White or Kheer text on red surfaces
- Logo bottom-right (white or Kheer variant on red)

### Dashboard / internal tool
- Plus Jakarta Sans everywhere
- Ando Red for primary actions, KPI highlights
- Cloud for dividers and borders
- Ebony for body text
- White background — light theme by default

### Email signature
- Plain text only
- No graphics, no logo
- Brand presence comes through tone, not styling

## Currency hygiene

Ando operates in:
- **KES** (Kenyan Shilling) — Nairobi market
- **RWF** (Rwandan Franc) — Kigali market

Never mix currencies in a single figure, table, or chart axis. If a document covers both jurisdictions, segment by country and clearly label.

## Open items

- **Logo in monochrome SVG:** currently only red SVG and black PNG exist. A black SVG cut would be useful for mono-print scenarios.
