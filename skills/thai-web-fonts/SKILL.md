---
name: thai-web-fonts
description: Select and integrate free Thai web fonts (WOFF2, static and variable) from Thai Web Fonts (fonts.wayla.app) via jsDelivr CDN or self-hosted archives. Use when adding Thai typography, choosing looped or loopless Thai fonts, or generating @font-face / CSS stylesheet links.
---

# Thai Web Fonts

Use **Thai Web Fonts** (`https://fonts.wayla.app`) to discover, select, and integrate free-to-use Thai web fonts (WOFF2) via jsDelivr CDN or `.zip` downloads.

## 1. Fetch the Font Catalog First

Always fetch the machine-readable catalog before recommending font names, weights, or file paths:

```text
https://fonts.wayla.app/fonts.json
```

Each entry in `fonts[]` provides:
- `slug`, `title`, `titleThai`, `namespace`
- `type`: `sans-serif` | `serif` | `monospace` | `cursive`
- `loop`: `looped` (มีหัว, high legibility for body text) | `loopless` (ไม่มีหัว, modern/UI headings)
- `category`: `("body" | "heading" | "display" | "handwriting")[]` (intended use cases; a font may belong to multiple categories)
- `weights` & `defaultWeight`
- `variable`: `{ weight?: { min, max }, width?: { min, max }, only?: boolean } | null`
- `external`: `boolean`
- `css`: `{ static: string | null, variable: string | null } | null`
- `files`: exact `.woff2` filenames in the font directory
- `downloadUrl`: `.zip` archive URL
- `markdownUrl`: detailed Markdown page (`https://fonts.wayla.app/fonts/<slug>.md`)

## 2. Choose the Right Font

- **Body text / high readability**: filter by `category` containing `"body"` and prefer `loop: "looped"`.
- **Modern UI / headings**: filter by `category` containing `"heading"` and prefer `loop: "loopless"`.
- **Display / handwriting**: filter by `category` containing `"display"` or `"handwriting"` for hero titles, posters, or casual accents.
- **Performance**: prefer fonts with `variable !== null` when multiple weights are needed, so the browser loads a single variable `.woff2` file.

## 3. Generate CSS / HTML Integration

### Standard CDN Fonts (`external: false`)

Check `css.static` and `css.variable` from `fonts.json`:

- **Variable-only fonts** (`variable.only === true`, e.g. `GoogleSansThai`, `GoogleSansThaiLoopless`): `css.static` is `null`. Only use `css.variable`:
  ```html
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/lazywasabi/thai-web-fonts@7/fonts/GoogleSansThai/var/GoogleSansThai[wght].css">
  ```
- **Static + Variable fonts**: use `css.variable` for modern browsers or `css.static` for individual weight subsets:
  ```html
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/lazywasabi/thai-web-fonts@7/fonts/Anuphan/var/Anuphan[wght].css">
  ```
- **Static-only fonts** (`variable === null`): use `css.static`:
  ```html
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/lazywasabi/thai-web-fonts@7/fonts/Sarabun/Sarabun.css">
  ```

Then apply `font-family` using the font's `title` (from `fonts.json`):

```css
body {
  font-family: 'Anuphan', sans-serif;
}
```

### Version Pinning on jsDelivr

Thai Web Fonts uses SemVer tags on `lazywasabi/thai-web-fonts`:
- `@7` (major, recommended default) — receives compatible updates and new fonts without breaking URLs
- `@7.10` (minor) / `@7.10.0` (exact patch, see `version` in `fonts.json`) — stricter pinning
- `@latest` — always latest, shorter cache

See `https://fonts.wayla.app/docs/versioning.md` for details.

### External Fonts (`external: true`)

Fonts with `external: true` (such as `MiSansThai`) are **not** hosted on the `lazywasabi/thai-web-fonts` jsDelivr CDN (`css` is `null`). Fetch `markdownUrl` (`https://fonts.wayla.app/fonts/<slug>.md`) for their specific hosting/download instructions and custom weight scale.

### Self-Hosting

Use `downloadUrl` from `fonts.json` to download the `.zip` archive, or build direct `.woff2` URLs from `<cdnBase>/<namespace>/<file>` using exact entries from `files[]`.
