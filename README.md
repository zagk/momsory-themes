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
  "updated": "2026-12-28",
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
- `preview.bg` and `preview.accent` are required hex colors for a preview card
  (`panel`, `text`, `accentAlt` are optional and derived when omitted).
- `fonts` lists bundled font files installed to `<config>/themes/<id>/fonts/`
  (max 8, `.ttf`/`.otf`/`.woff2`/`.woff`, 8 MiB each, 16 MiB total, SHA-256
  over the downloaded file).
- Theme JSON files follow the Momsory theme schema (`momsory: "theme"`,
  `version: 1`, `name`, optional `author`/`about`/`tags`/`mode`, `colors`
  with at least `bg`/`panel`/`text`/`accent`, optional `fonts.ui`/`fonts.mono`
  family or 1–4 family fallback stack).

## Fonts

`abel-editorial` bundles **Abel** (SIL Open Font License 1.1) as
`fonts/Abel-Regular.woff2`; the license text is in `fonts/Abel-OFL.txt`.

## Contributing

Open a pull request adding `themes/<id>.json` (and optional `fonts/`), update
`index.json` with the SHA-256 and preview colors, and keep `index.html`
working (it renders `index.json` directly).
