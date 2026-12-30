# momsory-themes

Default remote theme gallery for the momsory GPUI player, served with GitHub Pages:

- Index: <https://zagk.github.io/momsory-themes/index.json>
- Gallery page: <https://zagk.github.io/momsory-themes/>
- Themes: `themes/<id>.json` (code-free Momsory theme JSON)
- Font bundles: `fonts/*.woff2` / `*.ttf` / `*.otf` / `*.woff` (referenced from index `fonts`)

## Index schema (`index.json`)

```json
{
  "version": 1,
  "name": "Momsory Themes",
  "updated": "2026-12-30",
  "revoked": [],
  "themes": [
    {
      "id": "aurora-dusk",
      "name": "Aurora Dusk",
      "author": "zagk",
      "about": "Deep north-sky navy with an aurora green accent.",
      "tags": ["dark", "aurora", "green"],
      "mode": "dark",
      "version": "1.0.0",
      "file": "themes/aurora-dusk.json",
      "sha256": "<64-char lowercase hex of the theme file>",
      "preview": {
        "bg": "#0d1117", "panel": "#161b22", "text": "#e6edf3",
        "accent": "#39d353", "accentAlt": "#2ea043"
      },
      "fonts": [{ "file": "fonts/Abel-Regular.woff2", "sha256": "<hex>" }]
    }
  ]
}
```

- `id` must be 2–64 lowercase letters, digits and single hyphens and must not
  collide with a built-in theme (`midnight-studio`, `odyssey-paper`,
  `matcha-grove`, `neon-harbor`, `ember-slate`).
- `file` is relative to `index.json` (no `..`, absolute paths or other
  schemes); the app caps downloads at 64 KiB per theme and verifies `sha256`.
- `revoked` is an optional list of withdrawn theme ids (trimmed, lowercased,
  deduplicated, kebab ids, at most 256, no built-in ids). Revoked entries stay
  in `themes` but are hidden from the app's remote cards and active count; if a
  revoked theme is still installed locally the app keeps the local copy and
  shows a withdrawal warning with a delete suggestion.
- `preview.bg` and `preview.accent` are required hex colors for a preview card
  (`panel`, `text`, `accentAlt` are optional and derived when omitted; `text`
  falls back to a readable light or dark color based on the background
  luminance).
- `fonts` lists bundled font files installed to `<config>/themes/<id>/fonts/`
  (max 8, `.ttf`/`.otf`/`.woff2`/`.woff`, 8 MiB each, 16 MiB total, SHA-256
  over the downloaded file).
- Theme JSON files follow the Momsory theme schema (`momsory: "theme"`,
  `version: 1`, `name` 1–40 chars, optional `author`/`about` (≤160) /`tags`
  (≤5 tags of 1–16 chars, no `http…` links) /`mode`, `colors` with at least
  `bg`/`panel`/`text`/`accent`, optional `fonts.ui`/`fonts.mono` family or 1–4
  family fallback stack).
- Optional `style` object (all fields optional, also editable in Theme Studio):
  `corners` (`default`/`square`/`soft`/`round`), `stripes` (bool), `density`
  (`default`/`compact`), `textScale` (0.85–1.2), `typeRoles`
  (`heading`/`body`/`caption`, 0.8–1.3), `widgetScales`
  (`sidebar`/`playlist`/`player`/`pages`, 0.8–1.3), `margin` (outer content
  margin in px, 0–32, default 14; `0` is grid mode: no margins/gaps and square
  corners), `motion` (`full`/`reduced`), `backdrop` (`solid`/`gradient`).
  `pine-ledger` exercises
  every style group plus UI/mono fallback stacks; `linen-grove` applies the
  style fields to a light theme.

## Current themes

- **aurora-dusk** (dark): deep north-sky navy with an aurora green accent.
- **paper-day** (light): warm paper surfaces with a burnt amber accent.
- **rose-quartz** (dark): muted plum panels with a bright rose quartz accent.
- **nord-frost** (dark): cool slate blue panels with an icy frost blue accent.
- **abel-editorial** (light): cream editorial page with the bundled Abel font
  and Korean fallbacks.
- **pine-ledger** (dark, 2026-12-30): deep pine panels with a warm brass
  accent; soft corners, row stripes, compact density, `textScale` 1.05,
  heading/caption role scales, sidebar/playlist widget scales, reduced motion
  and a gradient backdrop (added to showcase the theme `style` schema).
- **linen-grove** (light, 2026-12-30): warm linen surfaces with a fresh
  forest green accent; soft corners, row stripes, a gradient backdrop and a
  1.05 heading role scale.

## Fonts

`abel-editorial` bundles **Abel** (SIL Open Font License 1.1) as
`fonts/Abel-Regular.woff2`; the license text is in `fonts/Abel-OFL.txt`.

## Contributing

Open a pull request adding `themes/<id>.json` (and optional `fonts/`), update
`index.json` with the SHA-256 and preview colors, and keep `index.html`
working (it renders `index.json` directly).
