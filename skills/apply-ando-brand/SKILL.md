---
name: apply-ando-brand
description: Action skill — apply Ando's brand to existing content. Use when the user explicitly says "make this on-brand," "apply Ando branding to this," "rebrand this document," "Ando-ify this," "use our brand on this," "convert this to Ando style," or hands over a doc/deck/asset that needs to be visually aligned to Ando. Always reads the ando-brand skill first to load the design system, then applies it to the target file.
---

# Apply Ando Brand

Use when the user wants existing content rewritten or reformatted to match Ando's brand.

## Resolving asset paths (read first)

This skill reuses the assets bundled in the sibling `ando-brand` skill. Both live inside the same plugin, so resolve paths at runtime — never hardcode an absolute path (it would be tied to one machine and OS).

- Assets root: `${CLAUDE_PLUGIN_ROOT}/skills/ando-brand/assets`.
- If `${CLAUDE_PLUGIN_ROOT}` is not set, locate this `SKILL.md`, go up to the plugin root, then into `skills/ando-brand/assets`. (A relative `../ando-brand/assets/...` reference from this skill also resolves, since both skills are copied together inside the plugin.)

Resolve the assets directory once into a variable and build every path from it.

## Workflow

1. **Load the brand system.** Read the bundled `ando-brand` SKILL.md (in this same plugin) before doing anything. Do not improvise brand decisions.
2. **Identify the input.** Confirm the file type and whether the user wants a copy edit, visual rebrand, or both. Visual rebrand only is the default unless they say otherwise.
3. **Preserve content.** Do not alter substance, legal language, or numbers without explicit permission. Brand application is a visual treatment, not a rewrite.
4. **Apply the brand:**
   - Replace any other logo with the resolved path to `logos/ando-logo-red.svg` under the `ando-brand` assets directory (see **Resolving asset paths** above). Do not hardcode an absolute path.
   - Embed Plus Jakarta Sans from the bundled font files via `@font-face`, building the `src` URLs from the resolved fonts directory (see the `ando-brand` skill's embedding section).
   - Swap color values to the primary palette (`#D82B1F` red, `#000000` black, etc.).
   - Apply light-header / red-accent layout pattern. Never heavy dark headers.
   - Use Ebony for body, Cloud for dividers, Kheer for soft callouts.
5. **Verify before delivery:**
   - For PDFs: check the font table actually contains Plus Jakarta Sans (do not trust `@font-face` silently).
   - Render the first page as an image and visually inspect — logo placement, no overlapping titles, proper white space.
   - Check currency hygiene if applicable (KES for Nairobi, RWF for Kigali, never mixed).
6. **Deliver.** Provide the path or link to the final file in the user's workspace (e.g. a `computer://` link in Cowork/Desktop, or the output file path in other environments).

## Common requests

- **"Rebrand this PDF":** Read source content → build HTML with brand CSS → render via WeasyPrint with `base_url` set to the resolved plugin assets directory so font/logo paths resolve on any OS.
- **"Make this deck on-brand":** Open .pptx → update master slide colors, fonts, and logo references → reapply layouts.
- **"On-brand this email":** Strip ornament. Plus Jakarta Sans for any styled inline. No logo in body. Brand presence via tone.

## Hard rules

- Never hardcode an absolute asset path — always resolve from `${CLAUDE_PLUGIN_ROOT}` (or this skill's location) at runtime.
- Never recreate the logo as text. Always reference the bundled SVG.
- Never use a font other than Plus Jakarta Sans unless the user explicitly approves.
- Never invent hex codes. Use only the documented primary or secondary palette.
- Never apply dark-banner headers — Ando's brand uses light, clean headers with red accents.
- Never assume an `@font-face` rule worked in PDF output. Inspect the font table or render a preview.
