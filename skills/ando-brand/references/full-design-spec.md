# Ando Brand System — Full Spec

Reference material for when the main SKILL.md isn't enough. Load this when working on complex branded outputs — multi-page documents, full campaigns, identity-heavy collateral.

## Logo — full asset inventory

All files in this skill under `assets/logos/`:

| File | Format | Use |
|---|---|---|
| `ando-logo-red.svg` | Vector | **Default.** Scales infinitely. Use for HTML, PDFs, presentations, large print. |
| `ando-logo-black.png` | Raster | Mono black on light backgrounds (faxed forms, single-color print). |
| `ando-logo-white.png` | Raster | On dark backgrounds. On Ando Red, use the Kheer version. |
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

**Plus Jakarta Sans** is the Ando standard for body, labels, UI, tables, big figures, social posts and official documents. **Instrument Serif** is the display serif for cover titles, page headlines and section titles in decks and branded PDFs. See the main SKILL.md for its settings. No other fonts without explicit approval.

The reference image shows the type system before Instrument Serif was added.

Weights available in this plugin:

```
PlusJakartaSans-Light.ttf      (300)  — long-form body, large lede display
PlusJakartaSans-Regular.ttf    (400)  — body copy, captions
PlusJakartaSans-Medium.ttf     (500)  — subheads, labels, eyebrows
PlusJakartaSans-Bold.ttf       (700)  — inline emphasis, section headings in official documents
PlusJakartaSans-ExtraBold.ttf  (800)  — big figures, card titles, social and dashboard headlines
```

### Typographic ratios (Plus Jakarta Sans)

These apply to official documents and other all-Jakarta outputs. In decks and branded PDFs, titles are Instrument Serif: page headline about 32pt, cover title about 88 to 96pt, section title about 15.5pt.

- Body: 11pt / 1.65 line-height
- Subhead: 13pt Medium
- Section heading: 18pt Bold, letter-spacing -0.015em
- Page title: 30pt ExtraBold, letter-spacing -0.025em
- Hero / cover: 42–48pt ExtraBold, letter-spacing -0.03em

### Word spacing and kerning — the measured problem

Plus Jakarta Sans is set on a 1000-unit em. Measured from the bundled files:

| Metric | Value | Note |
|---|---|---|
| `space` advance | 170 | 0.17em — very tight for a grotesque |
| Lowercase sidebearings | ~55 per side | 0.11em letter gaps |
| Word-gap : letter-gap ratio | **~1.5 : 1** | Readable typography wants 2.2–2.8 : 1 |
| GPOS kern pairs | 299 | **No lowercase-to-lowercase pairs** |

Two consequences, both visible in any untreated Ando document:

1. **Words fuse.** At a 1.5:1 ratio the eye does not reliably separate words — "Prove it in four stores" reads as "Proveit infour stores".
2. **Words appear to break internally.** `t` is narrow (388 advance) with a 55-unit right sidebearing, and there is no `te` / `ta` / `ti` kern pair, so "definitive" reads as "definit ive" and "standards" as "st andards".

This was verified against the official Google Fonts release and the `@fontsource/plus-jakarta-sans` npm build — identical metrics, 299 pairs, same gaps. **The bundled font files are correct; the correction belongs in the type styles.** Do not go looking for a "better build" and do not substitute another typeface.

Negative tracking compounds it: CSS `letter-spacing` scales the space glyph as well, so a 40pt headline at `-0.028em` has a 0.142em word space against 0.082em letter gaps — still 1.7:1.

### Corrected ratios

Apply on top of the scale above:

| Element | letter-spacing | word-spacing |
|---|---|---|
| Body / long-form | -0.006em | +0.07em |
| Lede / intro | -0.006em | +0.075em |
| Section heading | -0.015em | +0.075em |
| Page title / hero | -0.025 to -0.03em | +0.082em |
| Tracked uppercase labels | +0.14 to +0.20em | +0.15em |
| Footnotes / small print | 0 | +0.06em |
| Large figures (KES, counts) | -0.04em | normal |

Always enable kerning and contextual alternates explicitly (`font-kerning:normal; font-feature-settings:"kern" 1,"liga" 1,"calt" 1`) rather than relying on defaults, and add `text-rendering:optimizeLegibility` for print output.

### Non-breaking spaces

Use these in every branded document:

| Pattern | Reason |
|---|---|
| `&nbsp;&mdash;` | Em dash hugs the preceding word, never starts a line |
| `&nbsp;&middot;` | Same for separator middots in labels and strips |
| `KES&nbsp;`, `RWF&nbsp;` | Currency never separates from its figure |
| `Week&nbsp;0`, `Q3&nbsp;2026` | Short references never break mid-phrase |

### Logo sublines

Letter-spaced sublines under a wordmark, in any endorsed lockup, need the word gap widened by hand: add roughly **0.85 × cap-height** to the space advance *before* solving for the tracking that fills the wordmark width. Without it the word gap collapses into the letter tracking and the two words read as one.

### Reflow check

The correction widens set lines by 3–5%. After applying it, re-inspect every page: headlines that previously fit one line may wrap, pushing content into whatever sits below. Render pages as images and look before delivering — this is the most common way a corrected document ships broken.

## Design principles in detail

### 1. Minimalism, not minimalism-as-aesthetic
The Japanese sense of *ma* — negative space as content. Don't fill a page because there's room. Strip until removing the next thing would break meaning, then stop.

### 2. Restraint with color
Red carries Ando. Saffron and Tang are seasoning. One accent color per surface; if you need more, you're probably designing wrong. Black-and-red is the default — color is earned, not granted.

### 3. Light, clean headers
Black ink on white, with a thin red accent rule beneath. Never heavy banners, never dark filled headers. The solid red cover is the one exception. The brand looks like clarity, not weight.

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
- Follow the deck house style in the main SKILL.md, which has the starting CSS
- Cover: solid Ando Red, Kheer logo top-left, Kheer Instrument Serif title, version number
- Body slides: red eyebrow, black Instrument Serif title, red line beneath, red logo top-right, body in Regular
- Boxes: rounded corners, thin Ebony outline, solid offset shadow. Gantt bars stay flat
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
- Logo bottom-right (Kheer variant on red)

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
- **ZAR** (South African Rand) — South Africa market

Never mix currencies in a single figure, table, or chart axis. If a document covers more than one country, segment by country and clearly label.

## Open items

- **Logo in monochrome SVG:** currently only red SVG and black PNG exist. A black SVG cut would be useful for mono-print scenarios.
- **Endorsed sub-brand lockups:** derive any sub-brand from the real Ando glyphs where they exist and matched construction where they do not, never a substitute typeface.
