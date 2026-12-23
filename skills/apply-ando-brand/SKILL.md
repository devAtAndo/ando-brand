---
name: apply-ando-brand
description: Action skill — apply Ando's brand to existing content. Use when the user explicitly says "make this on-brand," "apply Ando branding to this," "rebrand this document," "Ando-ify this," "use our brand on this," "convert this to Ando style," or hands over a doc/deck/asset that needs to be visually aligned to Ando. Always reads the ando-brand skill first to load the design system, then applies it to the target file.
---

# Apply Ando Brand

Use when the user wants existing content rewritten or reformatted to match Ando's brand.

## Workflow

1. **Load the brand system.** Read the bundled `ando-brand` SKILL.md (in this same plugin) before doing anything. Do not improvise brand decisions.
2. **Identify the input.** Confirm the file type and whether the user wants a copy edit, visual rebrand, or both. Visual rebrand only is the default unless they say otherwise.
3. **Preserve content.** Do not alter substance, legal language, or numbers without explicit permission. Brand application is a visual treatment, not a rewrite.
4. **Apply the brand:**
   - Replace any other Ando logo with the right file from `../ando-brand/assets/logos/` (red SVG by default, Kheer PNG on red). Paths are relative to this skill's folder. Leave partner and customer logos as they are.
   - Embed Plus Jakarta Sans from the bundled font files via `@font-face`. For decks and branded PDFs, also embed Instrument Serif and use it for titles.
   - For decks and branded PDFs, apply the house style in the `ando-brand` SKILL.md: landscape, red cover, no commas in headlines, boxes with solid offset shadows, flat Gantt bars.
   - Apply the Plus Jakarta Sans spacing correction (word-spacing, tracking, kerning) from the `ando-brand` SKILL.md. Untreated, the typeface's 0.17em word space makes words fuse — this is not optional.
   - Swap color values to the primary palette (`#D82B1F` red, `#000000` black, etc.).
   - Apply light-header / red-accent layout pattern. Never heavy dark headers.
   - Use Ebony for body, Cloud for dividers, Kheer for soft callouts.
5. **Verify before delivery:**
   - For PDFs: check the font table actually contains Plus Jakarta Sans, and Instrument Serif where titles use it (do not trust `@font-face` silently).
   - Render the first page as an image and visually inspect — logo placement, no overlapping titles, proper white space.
   - Zoom in on a paragraph and confirm word gaps read clearly and no word looks broken mid-way ("definit ive" means the spacing correction is missing or was overridden).
   - The spacing correction widens lines 3–5%: check that no headline newly wrapped into the block beneath it.
   - Check currency hygiene if applicable (KES for Kenya, RWF for Rwanda, ZAR for South Africa, never mixed).
6. **Deliver.** Save as a new version, never over the original, and give the user the final file.

## Common requests

- **"Rebrand this PDF":** Read source content, build HTML with the brand CSS, then print to PDF with Chrome or Chromium.
- **"Make this deck on-brand":** Open .pptx → update master slide colors, fonts, and logo references → reapply layouts.
- **"On-brand this email":** Strip ornament. Plus Jakarta Sans for any styled inline. No logo in body. Brand presence via tone.

## Hard rules

- Never recreate the logo as text. Always reference the bundled SVG.
- Never use a font other than Plus Jakarta Sans and Instrument Serif (titles in decks and branded PDFs only) unless the user explicitly approves.
- Never invent hex codes. Use only the documented primary or secondary palette.
- Never apply dark-banner headers — Ando's brand uses light, clean headers with red accents. The solid red cover is the one exception.
- Never assume an `@font-face` rule worked in PDF output. Inspect the font table or render a preview.
- Never ship Plus Jakarta Sans at default spacing. The word-space correction is part of the brand, not a preference.
