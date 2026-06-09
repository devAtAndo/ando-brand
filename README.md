# Ando Brand — Claude Code Plugin

The Ando brand and design system, bundled as a Claude Code plugin. Once installed, Claude has the official Ando logos, Plus Jakarta Sans fonts, color palette, and design rules built in — no folder management, no broken paths, no asking "do you have the brand files?"

---

## Who this is for

Anyone at Ando who uses Claude Code — designers, marketers, ops, engineers — and wants Claude to produce on-brand work without copying files around.

**You do not need to be technical.** If you can copy and paste two commands into a terminal, you can install this.

---

## Step 1 — Install Claude Code (skip if you already have it)

If you've never used Claude Code before, install it first:

1. Go to https://claude.com/claude-code and follow the install instructions for your machine (Mac, Windows, or Linux).
2. Open a terminal (on Mac: press `Cmd + Space`, type "Terminal", press Enter).
3. Type `claude` and press Enter. You should see Claude Code start up.

If `claude` runs, you're ready. Press `Ctrl + C` to exit, or keep the session open for Step 2.

---

## Step 2 — Install the Ando brand plugin

Inside a running Claude Code session, type these two commands, one at a time, and press Enter after each:

```
/plugin marketplace add andofoods/ando-brand
```

```
/plugin install ando-brand@ando-brand
```

That's it. You should see a confirmation that the plugin is installed and enabled.

> **Note:** Replace `andofoods/ando-brand` with the actual GitHub `owner/repo` path where this lives if it's hosted somewhere else.

---

## Step 3 — Check it works

Still inside Claude Code, ask:

> What's the Ando brand color for buttons?

Claude should respond with `Ando Red #D82B1F` (and probably tell you about the rest of the palette). If it does, the plugin is working.

You can also run `/plugin` to see `ando-brand` listed as enabled.

---

## How to use it

Once installed, no setup is needed. Just ask Claude things like:

- "Make this proposal on-brand."
- "Build a one-pager for the Kigali launch using Ando branding."
- "Rebrand this PDF to Ando."
- "Design a social card for our new menu launch."
- "What's our brand color for buttons?"

The plugin triggers automatically — Claude reads the spec, uses the bundled assets, applies the rules.

---

## What's inside

**Skills**
- `ando-brand` — the full design system. Loads automatically when you're working on anything Ando-branded.
- `apply-ando-brand` — action skill. Use when you have an existing file you want rebranded to Ando.

**Assets**
- Logos (red SVG, black/white/kheer PNG variants)
- Plus Jakarta Sans (5 weights: Light, Regular, Medium, Bold, ExtraBold)
- Visual reference images (primary + secondary palettes, typography, logo rules)

---

## What's in the brand

- **Logo:** Italic, high-contrast wordmark. Always use the SVG, never recreate as text.
- **Color:** Ando Red `#D82B1F` is primary. Ebony, Saffron, Kheer, Tang, Cloud round out the palette.
- **Type:** Plus Jakarta Sans, every weight. No substitutions.
- **Design principles:** Minimalism, restraint with color, light/clean headers, hierarchy through type scale, vector-first, Africa-built confidence.

---

## Troubleshooting

**`/plugin marketplace add` says "not found"**
Double-check the GitHub path you typed. It should be `owner/repo` (e.g. `andofoods/ando-brand`), not a full URL.

**The plugin installed but Claude isn't using it**
Restart Claude Code (close the terminal session and run `claude` again). Plugins are loaded at startup.

**Claude says it can't find the logo or fonts**
The plugin uses `${CLAUDE_PLUGIN_ROOT}` to resolve assets at runtime. If something looks broken, run `/plugin` to confirm `ando-brand` is enabled. If it isn't, run:
```
/plugin install ando-brand@ando-brand
```

**I want to uninstall it**
```
/plugin uninstall ando-brand@ando-brand
```

**Still stuck?** Email dev@andofoods.co with a screenshot of the terminal.

---

## Updating the plugin

When new brand assets ship, run:

```
/plugin marketplace update ando-brand
/plugin install ando-brand@ando-brand
```

This pulls the latest from GitHub and re-installs.

---

## For maintainers

To update assets or rules:

1. Edit `skills/ando-brand/SKILL.md` for changes to the canonical brand summary.
2. Edit `skills/ando-brand/references/full-design-spec.md` for deeper reference content.
3. Replace files in `skills/ando-brand/assets/` to swap logos, fonts, or palette refs.
4. Bump `version` in `.claude-plugin/plugin.json` (semver).
5. Commit and push to `main`. Users get the update via `/plugin marketplace update ando-brand`.

### Repo layout

```
ando-brand/
├── .claude-plugin/
│   ├── marketplace.json    # makes the repo installable as a marketplace
│   └── plugin.json         # plugin manifest (name, version, author)
├── skills/
│   ├── ando-brand/         # brand spec + assets
│   │   ├── SKILL.md
│   │   ├── references/
│   │   └── assets/
│   │       ├── logos/
│   │       ├── fonts/
│   │       └── palette-refs/
│   └── apply-ando-brand/   # action skill
│       └── SKILL.md
├── LICENSE
└── README.md
```

---

## Contact

For brand questions or plugin issues: **dev@andofoods.co**
