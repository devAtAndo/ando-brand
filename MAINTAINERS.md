# Maintaining the Ando brand plugin

To update assets or rules:

1. Edit `skills/ando-brand/SKILL.md` for changes to the canonical brand summary
2. Edit `skills/ando-brand/references/full-design-spec.md` for deeper reference content
3. Replace files in `skills/ando-brand/assets/` to swap logos, fonts, or palette refs
4. Bump the version in `.claude-plugin/plugin.json` (semver)
5. Zip the contents of this folder, with `.claude-plugin/` at the top level, and publish it as below

Never write an absolute path into a skill file. Keep `assets/` paths relative to the skill folder, or the logos and fonts will only load on the machine that made the package.

## Hosting for the whole company

**Upload (simplest).** An Owner of Ando's Claude Team or Enterprise organization opens Organization settings > Plugins & skills, chooses Add > Upload a plugin, and selects the zip. Set access to "Installed by default" so nobody has to install it. To update, upload a new zip with the same plugin name.

**Sync from GitHub.** Put this folder at `plugins/ando-brand/` in a **private** repository, add the file below as `.claude-plugin/marketplace.json` at the repository root, then choose Add > Sync from GitHub on the same settings page. Updates then come from pushes to the default branch.

```json
{
  "name": "ando",
  "owner": { "name": "Ando" },
  "plugins": [{ "name": "ando-brand", "source": "./plugins/ando-brand" }]
}
```

Guide: https://support.claude.com/en/articles/13837433-manage-plugins-for-your-organization

## Changes in 0.4.1

- Rewrote the plugin description and README for the people who use it. Upkeep and hosting notes moved to this file.

## Changes in 0.4.0

- Fixed: logo and font paths pointed at one person's computer. They are now relative and work anywhere.
- Added: starting CSS for landscape decks and PDFs.
- Added: rules on empty space, missing characters, the tagline and ZAR.
- Fixed: older lines that contradicted the red cover and Instrument Serif titles.
- Added: font licence files.

## Changes in 0.3.0

- Added Instrument Serif for titles and the deck house style.
