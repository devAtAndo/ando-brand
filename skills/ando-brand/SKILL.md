---
name: ando-brand
description: Ando's brand and design system. Load this skill whenever the user is creating, editing, or branding any Ando-related output — documents, decks, social posts, dashboards, emails, posters, internal comms. Triggers include "make this on-brand," "Ando design," "Ando branding," "use our brand," "apply Ando colors/fonts/logo," "Ando style," "use the Ando logo," "Plus Jakarta Sans," "Ando red," or any request to create content that represents Ando publicly or internally. Also load proactively when a user asks Claude to design, format, or polish anything that will carry the Ando name.
---

# Ando Brand System

Apply this on every Ando-branded deliverable. Use the assets bundled in this skill — do not invent values, do not fall back to generic fonts, do not redraw the logo as text.

## Resolving asset paths (read first)

All asset paths in this skill are written **relative to this skill's own directory** (`skills/ando-brand/`). Never hardcode an absolute path — the plugin installs to a different location on every machine and OS.

Before referencing any asset (logo, font, palette image), resolve its absolute path at runtime on the current machine:

1. **Prefer the `${CLAUDE_PLUGIN_ROOT}` environment variable.** The assets root is `${CLAUDE_PLUGIN_ROOT}/skills/ando-brand/assets`.
2. **If that variable is not set**, locate the directory that contains *this* `SKILL.md` and use its `assets/` subfolder.

A clean pattern: resolve the assets directory once into a variable, then build every path from it.

```
# Resolve once, in whatever language you are generating with.
ASSETS = "<resolved absolute path to skills/ando-brand/assets on THIS machine>"
# e.g. via:  os.environ.get("CLAUDE_PLUGIN_ROOT") + "/skills/ando-brand/assets"
```

Then every path below is `ASSETS + "/logos/..."`, `ASSETS + "/fonts/..."`, etc. This keeps the skill working identically on macOS, Linux, and Windows, and for every teammate regardless of where they installed the plugin.

## Logo

Use the real logo file, never a text wordmark. Paths are relative to `assets/` (resolve as described above).

| File (under `assets/`) | When to use |
|---|---|
| `logos/ando-logo-red.svg` | **Default.** Vector, scales infinitely. Use for almost everything. |
| `logos/ando-logo-black.png` | Mono black on light backgrounds. |
| `logos/ando-logo-white.png` | On dark backgrounds. |
| `logos/ando-logo-kheer.png` | On Ando Red backgrounds — cream version. |

### Logo rules

- Always maintain clear space around the logo equal to the height of the lowercase "o."
- Never skew, stretch, rotate, or add a stroke.
- Never change the logo color outside the primary palette.
- Never place graphic assets behind or inside the logo.
- Never recreate the logo as styled text.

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

**Plus Jakarta Sans** is the Ando standard. Use it everywhere — headlines, body, captions, UI, documents, decks. No substitutions unless explicitly approved.

| Weight | Role |
|---|---|
| ExtraBold (800) | Hero headlines, cover titles |
| Bold (700) | Section headings, emphasis |
| Medium (500) | Subheads, labels, small caps |
| Regular (400) | Body copy, captions |
| Light (300) | Long-form body, large display lede |

### Font files

All bundled under `assets/fonts/plus-jakarta-sans/` (resolve the absolute path as described in **Resolving asset paths** above):

```
PlusJakartaSans-Light.ttf       (300)
PlusJakartaSans-Regular.ttf     (400)
PlusJakartaSans-Medium.ttf      (500)
PlusJakartaSans-Bold.ttf        (700)
PlusJakartaSans-ExtraBold.ttf   (800)
```

### Embedding (HTML / PDF / WeasyPrint / ReportLab)

First resolve the fonts directory at runtime, then substitute it into the `src` URLs. Do **not** paste an absolute path from another machine — build it from `${CLAUDE_PLUGIN_ROOT}` (or this skill's location) so it is correct on the current OS.

Let `FONTS` = the resolved absolute path to `assets/fonts/plus-jakarta-sans/`. Generate the CSS with that value substituted in:

```css
@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('FONTS/PlusJakartaSans-Light.ttf') format('truetype');
  font-weight: 300;
}
@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('FONTS/PlusJakartaSans-Regular.ttf') format('truetype');
  font-weight: 400;
}
@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('FONTS/PlusJakartaSans-Medium.ttf') format('truetype');
  font-weight: 500;
}
@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('FONTS/PlusJakartaSans-Bold.ttf') format('truetype');
  font-weight: 700;
}
@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('FONTS/PlusJakartaSans-ExtraBold.ttf') format('truetype');
  font-weight: 800;
}

body  { font-family: 'Plus Jakarta Sans', system-ui, sans-serif; font-weight: 400; }
h1, h2, h3 { font-family: 'Plus Jakarta Sans', sans-serif; font-weight: 800; letter-spacing: -0.02em; }
strong { font-weight: 700; }
```

**Cross-platform rendering notes:**
- Replace `FONTS` with the resolved absolute path **before** rendering. Forward slashes work in `url()` on all platforms, including Windows — do not switch to backslashes.
- Pass the resolved fonts directory (or the plugin root) as WeasyPrint `base_url` so relative paths resolve regardless of working directory.
- **Always verify the font is embedded in the output.** For PDFs, inspect the font table — do not assume `@font-face` worked.

## Design principles

When in doubt, default to these:

1. **Minimalism, not minimalism-as-aesthetic.** Strip pages to what's load-bearing. No ornament for ornament's sake.
2. **Restraint with color.** One accent per surface. Red carries the brand — let it work.
3. **Light, clean headers.** Black ink on white, accent below. Never heavy dark banners.
4. **Hierarchy through scale + weight**, not boxes and lines. A 42pt headline next to 11pt body does more work than a colored band.
5. **Vector first.** Logos and icons as SVG. PNG only when SVG isn't available.
6. **Show your work.** Real photography over stock. Real data over invented charts.
7. **Africa-built confidence.** The brand is from Nairobi and Kigali. Don't dilute with generic "global tech startup" cues.

## Quick reference by output type

- **Pitch deck:** Plus Jakarta Sans ExtraBold for titles, Regular for body. Ando Red as accent. Kheer for soft background panels. White space generous.
- **Official document (offer letter, policy, contract):** Plus Jakarta Sans throughout. Ando Red logo top-left. Ebony body text. Red as accent only. Light, clean headers.
- **Social post:** Plus Jakarta Sans ExtraBold headline, Regular caption. Full-bleed photo or solid Ando Red. White or Kheer text. Logo bottom-right.
- **Dashboard / internal tool:** Plus Jakarta Sans everywhere. Ando Red for primary actions and KPIs. Cloud for dividers. Ebony for text. Light theme.
- **Email signature:** Plain text only. No graphics. Brand presence via tone.

## Currency hygiene

Ando operates in two currencies — **KES** in Nairobi, **RWF** in Kigali. Never mix them in a single figure or table. If a document spans both jurisdictions, segment by country.

## Full reference

See `references/full-design-spec.md` for:
- Secondary palette swatches
- Logo clear-space and don'ts (with visual examples)
- Asset file inventory
- Edge cases and team-by-team templates

Bundled visual references live in `assets/palette-refs/` (resolve absolute paths as above):
- `primary-palette.png` — full primary swatches with RGB / CMYK / Hex
- `secondary-palette.png` — secondary palette swatches
- `typography.png` — type system overview
- `logo-clearspace.png` — clear-space rules
- `logo-donts.png` — what not to do with the logo
- `logo-variants.png` — all logo variants
