---
name: ando-brand
description: Ando's brand and design system. Load this skill whenever the user is creating, editing, or branding any Ando-related output — documents, decks, social posts, dashboards, emails, posters, internal comms. Triggers include "make this on-brand," "Ando design," "Ando branding," "use our brand," "apply Ando colors/fonts/logo," "Ando style," "use the Ando logo," "Plus Jakarta Sans," "Ando red," or any request to create content that represents Ando publicly or internally. Also load proactively when a user asks Claude to design, format, or polish anything that will carry the Ando name.
---

# Ando Brand System

Apply this on every Ando-branded deliverable. Use the assets bundled in this skill — do not invent values, do not fall back to generic fonts, do not redraw the logo as text.

## Finding the files

Every `assets/` and `references/` path here is relative to the folder that holds this SKILL.md. In the CSS examples, replace `SKILL_DIR` with that folder's absolute path. The path differs on every machine and in every session, so work it out each time. Never save an absolute path into this skill.

If you cannot reach the folder from where the output will be opened, embed the fonts and logo as base64.

## Logo

Use the real logo file, never a text wordmark.

| File | When to use |
|---|---|
| `assets/logos/ando-logo-red.svg` | **Default.** Vector, scales infinitely. Use for almost everything. |
| `assets/logos/ando-logo-black.png` | Mono black on light backgrounds. |
| `assets/logos/ando-logo-white.png` | On dark backgrounds. |
| `assets/logos/ando-logo-kheer.png` | On Ando Red backgrounds — cream version. |

### Logo rules

- Always maintain clear space around the logo equal to the height of the lowercase "o."
- Never skew, stretch, rotate, or add a stroke.
- Never change the logo color outside the primary palette.
- Never place graphic assets behind or inside the logo.
- Never recreate the logo as styled text.
- Never typeset the "Delivered with heart" tagline. It exists only as artwork, which is not in this package. Ask for the file.

## Color — primary palette

| Name | Hex | Role |
|---|---|---|
| **Ando Red** | `#D82B1F` | Primary brand color. Logo, headlines, accents. |
| **Ebony** | `#000000` | Primary text, high-contrast surfaces. |
| **Saffron** | `#FCB515` | Highlight, warmth, secondary accent. |
| **Kheer** | `#FFE9C5` | Soft cream — backgrounds, callouts. |
| **Tang** | `#FF6700` | Energy accent — use sparingly. |
| **Cloud** | `#BFBFBF` | Neutral gray — dividers, muted UI. |

**Rule:** Never invent shades. For tints, use opacity on a primary color (e.g. Ando Red at 10% for a soft callout background) — never a new hex.

Secondary palette and full swatches: see `references/full-design-spec.md`.

## Typography

**Plus Jakarta Sans** is the Ando standard for body, labels, captions, UI, tables and big figures.

**Instrument Serif** is the approved display serif for headers and titles in decks and branded PDFs (approved December 2026). Use it for cover titles, page headlines, and column and section titles. Never use it for body copy, labels, card titles or big numbers: those stay in Plus Jakarta Sans.

- File: `assets/fonts/instrument-serif/InstrumentSerif-Regular.ttf` (Google Fonts, Open Font License).
- It ships in one weight. Use the approved **"B2"** setting: weight 400 thickened with `-webkit-text-stroke: .012em currentColor`, tracking `-.028em`, word-spacing normal, line-height 1.
- On small serif titles (under ~17pt), ease tracking to `-.015em` so letters don't touch.
- The face is condensed, so set serif titles about 30% larger than the Jakarta equivalent (page headline ~32pt, cover title ~96pt).

```css
@font-face { font-family: 'Instrument Serif';
  src: url('SKILL_DIR/assets/fonts/instrument-serif/InstrumentSerif-Regular.ttf') format('truetype'); }
h1, .title, .section-title {
  font-family: 'Instrument Serif', serif; font-weight: 400;
  letter-spacing: -.028em; word-spacing: normal; line-height: 1;
  -webkit-text-stroke: .012em currentColor;
}
```

The Plus Jakarta Sans heading CSS and spacing corrections below still apply to any Jakarta headings (for example card titles, social posts and dashboards). The deck CSS further down makes the serif win inside `.page`. No other substitutions unless explicitly approved.

| Weight | Role |
|---|---|
| ExtraBold (800) | Big figures, card titles, social and dashboard headlines |
| Bold (700) | Emphasis, section headings in official documents |
| Medium (500) | Subheads, labels, small caps |
| Regular (400) | Body copy, captions |
| Light (300) | Long-form body, large display lede |

### Font files

All in `assets/fonts/plus-jakarta-sans/`:

```
PlusJakartaSans-Light.ttf       (300)
PlusJakartaSans-Regular.ttf     (400)
PlusJakartaSans-Medium.ttf      (500)
PlusJakartaSans-Bold.ttf        (700)
PlusJakartaSans-ExtraBold.ttf   (800)
```

### Embedding (HTML / PDF / WeasyPrint / ReportLab)

```css
@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('SKILL_DIR/assets/fonts/plus-jakarta-sans/PlusJakartaSans-Light.ttf') format('truetype');
  font-weight: 300;
}
@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('SKILL_DIR/assets/fonts/plus-jakarta-sans/PlusJakartaSans-Regular.ttf') format('truetype');
  font-weight: 400;
}
@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('SKILL_DIR/assets/fonts/plus-jakarta-sans/PlusJakartaSans-Medium.ttf') format('truetype');
  font-weight: 500;
}
@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('SKILL_DIR/assets/fonts/plus-jakarta-sans/PlusJakartaSans-Bold.ttf') format('truetype');
  font-weight: 700;
}
@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('SKILL_DIR/assets/fonts/plus-jakarta-sans/PlusJakartaSans-ExtraBold.ttf') format('truetype');
  font-weight: 800;
}

body  { font-family: 'Plus Jakarta Sans', system-ui, sans-serif; font-weight: 400;
        /* required spacing correction — see "Spacing correction" below */
        word-spacing: 0.07em; letter-spacing: -0.006em;
        font-kerning: normal; font-feature-settings: "kern" 1, "liga" 1, "calt" 1; }
h1, h2, h3 { font-family: 'Plus Jakarta Sans', sans-serif; font-weight: 800;
        letter-spacing: -0.028em; word-spacing: 0.082em; }
strong { font-weight: 700; }
```

**Always verify the font is embedded in the output.** For PDFs, inspect the font table — do not assume `@font-face` worked. WeasyPrint ignores `-webkit-text-stroke`, so serif titles come out thinner there: use Chrome or Chromium to print decks and branded PDFs.

### Spacing correction — required on every output

Plus Jakarta Sans ships a **0.17em word space** against **0.11em letter gaps**, and it has **no lowercase kern pairs**. Left uncorrected, words fuse together ("Proveit infour stores") and appear to break in the wrong places ("definit ive", "st andards"). This is the typeface's design, not a broken font file — the bundled files and the official Google Fonts build have identical metrics. **Correct it in CSS every time.**

```css
body{
  word-spacing:.07em;          /* lifts the word gap to ~0.24em */
  letter-spacing:-.006em;      /* tighter letters raise the contrast */
  font-kerning:normal;
  font-feature-settings:"kern" 1,"liga" 1,"calt" 1;
  text-rendering:optimizeLegibility;
}
h1,h2,h3,.title{ letter-spacing:-.028em; word-spacing:.082em }
.lede,.intro{ word-spacing:.075em }
.eyebrow,.label,.caption,.kicker,
[style*="text-transform:uppercase"]{ word-spacing:.15em }
.note,.footnote{ word-spacing:.06em; letter-spacing:0 }
.stat,.big-number{ word-spacing:normal }
```

Rules behind the numbers:

- **Negative tracking shrinks the space glyph too.** Any element with negative `letter-spacing` needs matching positive `word-spacing`, or the headline reads as one long word.
- **Tracked uppercase is the worst case.** At `letter-spacing:.20em` the letter gap nearly equals the word gap, so a label reads as one string. Give tracked caps `word-spacing:.15em` or more.
- **Leave large figures alone.** Big numbers (`KES 3.6m`, `1,000`) keep normal word spacing; tracking stays at `-.04em`.
- **Non-CSS output (PowerPoint, InDesign, Figma):** apply the equivalent — raise word spacing ~40% above default and set tracking to -6/1000 em for body, -28/1000 em for headlines.

### Sentence-level spacing

- `&nbsp;&mdash;` — an em dash hugs the word before it and never starts a line.
- `&nbsp;&middot;` — same for separator middots in labels and strips.
- `KES&nbsp;3.6m`, `RWF&nbsp;500k` — currency never separates from its figure.
- `Week&nbsp;0`, `Q3&nbsp;2026` — short references never break mid-phrase.

### Characters the fonts don't have

Neither font has the non-breaking hyphen, the check mark, the arrow or the greater-than-or-equal sign. Typed as text, they fall back to another typeface. Write the words instead ("at least 40", "leads to") or draw a small SVG icon.

### Logo and lockup sublines

Letter-spaced sublines under a wordmark need the word gap widened manually — add roughly **0.85 × cap-height** to the space advance before calculating tracking, or the word gap disappears into the letter tracking.

### After applying the correction

The fix widens lines by 3–5%. Re-check every page for reflow: headlines that fit on one line before may now wrap, and blocks below them can collide. Render and inspect before delivering.

## Design principles

When in doubt, default to these:

1. **Minimalism, not minimalism-as-aesthetic.** Strip pages to what's load-bearing. No ornament for ornament's sake.
2. **Restraint with color.** One accent per surface. Red carries the brand — let it work.
3. **Light, clean headers.** Black ink on white, accent below. Never heavy dark banners. The solid red cover is the one exception.
4. **Hierarchy through scale + weight** first. Boxes group content, they don't create hierarchy. A 42pt headline next to 11pt body does more work than a colored band.
5. **Vector first.** Logos and icons as SVG. PNG only when SVG isn't available.
6. **Show your work.** Real photography over stock. Real data over invented charts.
7. **Africa-built confidence.** The brand is from Nairobi and Kigali. Don't dilute with generic "global tech startup" cues.

## Deck and branded-PDF house style

These rules apply to every Ando presentation, report and branded PDF.

- **Landscape.** A4 landscape (297 x 210mm) for PDFs, 16:9 for slides.
- **Red cover first.** Solid Ando Red page with the Kheer logo, Kheer type and the version number.
- **No commas in headlines.** Rewrite rather than punctuate ("Seven products live by 31 March").
- **Modern boxes.** Text boxes and cards get slightly rounded corners, a thin Ebony outline and a solid offset shadow with no blur. Vary the shadow colour by meaning (Red, Saffron or Ebony).
- **Gantt charts stay flat.** Timeline and project-plan bars get no shadows and no outlines.
- **No big empty space at the bottom of a page.** Fill it with useful content, such as a key-dates strip, or with small Cloud-grey line icons and grey labels. If there is nothing useful to add, make the content larger.
- **No decorative patterns.** No kanga- or bead-style bands.
- **No supergraphics.** No giant type, pill shapes or geometric colour-blocking.
- **Versioning.** Never overwrite a file that has been shared. Put the version on the cover and in the file name. Small changes bump the minor (v2.3 to v2.4). Only major changes get a new whole number.
- **PDF safety.** Flat fills only. No CSS gradients or `mask-image` over photos: Firefox and other PDF.js viewers can show them as magenta. Darken the photo itself instead.

Starting CSS for a landscape PDF, used with the `@font-face` rules above:

```css
@page { size: A4 landscape; margin: 0; }
* { box-sizing: border-box; }
body { margin: 0; font-size: 10pt; line-height: 1.42; -webkit-print-color-adjust: exact; }
.page { width: 297mm; height: 209.8mm; padding: 11mm 15mm; position: relative; overflow: hidden; break-after: page; }
.page:last-child { break-after: auto; }
.page h1, .page h2 { font-family: 'Instrument Serif', serif; font-weight: 400; line-height: 1;
  letter-spacing: -.028em; word-spacing: normal; -webkit-text-stroke: .012em currentColor; margin: 0; }
.page h1 { font-size: 32pt; }
.page h2 { font-size: 15.5pt; letter-spacing: -.015em; margin-bottom: 2mm; }

.page.cover { background: #D82B1F; color: #FFE9C5; padding: 18mm 20mm; }
.cover img { height: 34px; }                 /* assets/logos/ando-logo-kheer.png */
.page.cover h1 { font-size: 88pt; line-height: .92; }

.header { display: flex; justify-content: space-between; align-items: flex-end;
  border-bottom: 2px solid #D82B1F; padding-bottom: 3mm; margin-bottom: 4mm; }
.header img { height: 19px; }                /* assets/logos/ando-logo-red.svg */
.eyebrow { font-size: 7pt; font-weight: 700; text-transform: uppercase; color: #D82B1F;
  letter-spacing: .15em; word-spacing: .2em; margin-bottom: 1.5mm; }

.box { border: 1.2px solid #000; border-radius: 2.5mm; background: #fff; padding: 3.5mm 4mm; }
.box.red     { box-shadow: 1.6mm 1.6mm 0 #D82B1F; }
.box.saffron { box-shadow: 1.6mm 1.6mm 0 #FCB515; }
.box.ebony   { box-shadow: 1.6mm 1.6mm 0 #000; }
.bar { height: 5.2mm; border-radius: 1mm; background: #D82B1F; }   /* Gantt: flat */
```

## Quick reference by output type

- **Pitch deck, report or branded PDF:** follow the deck house style above. Instrument Serif titles, Plus Jakarta Sans for everything else. Red cover, white pages, Kheer for soft panels.
- **Official document (offer letter, policy, contract):** Plus Jakarta Sans throughout. Ando Red logo top-left. Ebony body text. Red as accent only. Light, clean headers.
- **Social post:** Plus Jakarta Sans ExtraBold headline, Regular caption. Full-bleed photo or solid Ando Red. White or Kheer text. Logo bottom-right.
- **Dashboard / internal tool:** Plus Jakarta Sans everywhere. Ando Red for primary actions and KPIs. Cloud for dividers. Ebony for text. Light theme.
- **Email signature:** Plain text only. No graphics. Brand presence via tone.

## Currency hygiene

Ando reports in local currency: **KES** in Kenya, **RWF** in Rwanda and **ZAR** in South Africa. Never mix currencies in a single figure or table. If a document spans countries, segment by country.

## Full reference

See `references/full-design-spec.md` for:
- Secondary palette swatches
- Logo clear-space and don'ts (with visual examples)
- Asset file inventory
- Edge cases and team-by-team templates

Bundled visual references live in `assets/palette-refs/`:
- `primary-palette.png` — full primary swatches with RGB / CMYK / Hex
- `secondary-palette.png` — secondary palette swatches
- `typography.png` — type system overview
- `logo-clearspace.png` — clear-space rules
- `logo-donts.png` — what not to do with the logo
- `logo-variants.png` — all logo variants
