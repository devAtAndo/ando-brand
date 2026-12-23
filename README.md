# Ando Brand — Claude Plugin

The Ando brand and design system, bundled as a Claude plugin. Once installed, Claude has the official Ando logos, Plus Jakarta Sans fonts, color palette, and design rules built in — no folder management, no broken paths, no asking "do you have the brand files?"

Works with both the **Claude desktop app** (recommended for most people) and **Claude Code** (the terminal tool).

---

## Who this is for

Anyone at Ando who uses Claude — designers, marketers, ops, engineers — and wants Claude to produce on-brand work without copying files around.

**You do not need to be technical.** Pick the path that matches how you use Claude:

- **Claude desktop app →** download one file and click install. See _Install — Desktop app_ below.
- **Claude Code (terminal) →** paste two commands. See _Install — Claude Code_ below.

---

## Install — Desktop app (recommended)

1. Download **[`ando-brand.plugin`](ando-brand.plugin)** from this repo (open the file and click **Download**, or grab it from a release).
2. Open the Claude desktop app.
3. Drag `ando-brand.plugin` into a chat (or attach it), then press the **install / accept** button that appears on the file card.

That's it — both skills and all brand assets are now built in. Skills activate in **new** chats after installing. Skip to _Check it works_.

---

## Install — Claude Code

### Step 1 — Install Claude Code (skip if you already have it)

If you've never used Claude Code before, install it first:

1. Go to https://claude.com/claude-code and follow the install instructions for your machine (Mac, Windows, or Linux).
2. Open a terminal (on Mac: press `Cmd + Space`, type "Terminal", press Enter).
3. Type `claude` and press Enter. You should see Claude Code start up.

If `claude` runs, you're ready. Press `Ctrl + C` to exit, or keep the session open for Step 2.

---

### Step 2 — Install the Ando brand plugin

Inside a running Claude Code session, type these two commands, one at a time, and press Enter after each:

```
/plugin marketplace add devAtAndo/ando-brand
```

```
/plugin install ando-brand@ando-brand
```

That's it. You should see a confirmation that the plugin is installed and enabled.

---

## Check it works

In a **new** chat (desktop app) or Claude Code session, ask:

> What's the Ando brand color for buttons?

Claude should respond with `Ando Red #D82B1F` (and probably tell you about the rest of the palette). If it does, the plugin is working.

In Claude Code you can also run `/plugin` to see `ando-brand` listed as enabled.

---

## How to use it

Once installed, no setup is needed. Just ask Claude things like:

- "Make a landscape PDF report from these notes in Ando branding."
- "Make this proposal on-brand."
- "Design a social card for our new menu launch."
- "Turn this spreadsheet into an Ando dashboard."
- "Which red do we use for buttons?"

## What you get

- **Decks and PDFs:** landscape pages, a solid red cover, serif titles and boxes with a solid shadow.
- **Documents, social posts and dashboards:** clean white or red layouts in our main font.
- **Logo:** the real Ando logo in red, black, white and cream (Kheer).
- **Colours:** Ando Red, Ebony, Saffron, Kheer, Tang and Cloud.
- **Fonts:** Plus Jakarta Sans for text and numbers. Instrument Serif for titles in decks and branded PDFs.

## What's inside

- **ando-brand:** the design system. Claude loads it when you work on anything for Ando.
- **apply-ando-brand:** restyles a file you already have. It changes the look and leaves your words and numbers alone.

## Before you share

Check the numbers and names yourself. The plugin takes care of the look, not the facts.

Questions about the brand: hr@andofoods.co

- **Logo:** Italic, high-contrast wordmark. Always use the SVG, never recreate as text.
- **Color:** Ando Red `#D82B1F` is primary. Ebony, Saffron, Kheer, Tang, Cloud round out the palette.
- **Type:** Plus Jakarta Sans, every weight. No substitutions.
- **Design principles:** Minimalism, restraint with color, light/clean headers, hierarchy through scale + weight, vector-first, real photography over stock, Africa-built confidence.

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
5. Rebuild the desktop `.plugin` bundle so it stays in sync with the repo:
   ```
   zip -r ando-brand.plugin . -x "*.DS_Store" -x "./.git/*" -x "./.gitignore" -x "./ando-brand.plugin"
   ```
6. Commit and push to `main`. Claude Code users get the update via `/plugin marketplace update ando-brand`; desktop users re-download `ando-brand.plugin`.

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
├── ando-brand.plugin       # packaged bundle for the Claude desktop app
├── LICENSE
└── README.md
```

---

## Contact

For brand questions or plugin issues: **dev@andofoods.co**
Hosting and updating this plugin: see `MAINTAINERS.md`.
