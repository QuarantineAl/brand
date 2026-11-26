# quarantine brand

The org mark is the **Sealed Q**: a rounded box with one gap, and a tail that passes through it as the only way in or out. The steel-blue square inside is the core service.

## Folders

| Folder | What | Use it for |
|---|---|---|
| `symbol/` | Symbol only, 32×32 SVG in `light`, `dark`, `black`, `white` | Inline icons, docs, anywhere the name is already shown |
| `lockup/` | Symbol + `quarantine` wordmark, `horizontal` and `stacked`, same four themes, plus `@2x` PNGs | Headers, slides, website |
| `avatar/` | 512 SVG + 500/1024 PNG square tiles | GitHub org, npm scope, social. `dark` is the primary |
| `favicon/` | `favicon.svg` (switches with light/dark), `favicon.ico` (16/32/48), PNGs, `apple-touch-icon.png` | Web apps |
| `readme/` | Header lockup for light and dark GitHub themes | `profile/README.md` and repo READMEs |
| `products/<name>/` | Same set for each product | lazzaretto, kujtime, bem, ui |
| `tokens.json` | Colors and type | Toolkit design tokens |

Theme names describe the background: `light` = for light backgrounds (ink + steel), `dark` = for dark backgrounds (paper + light steel).

## Colors

| Token | Light | Dark |
|---|---|---|
| Ink / paper | `#141312` | `#ecebe8` |
| Canvas | `#fbfbfa` | `#171614` |
| Hairline | `#e5e3df` | `#333230` |
| Muted text | `#6b6863` | `#a19d96` |
| **Accent (steel)** | `#2f5a86` | `#6fa0d4` |
| Success | `#346538` | `#7cc47f` |
| Warning | `#956400` | `#e0aa4c` |
| Danger | `#9f2f2d` | `#ec8580` |

Product accents live only inside the product's core glyph and its own UI: lazzaretto `#aa3bff` / `#c084fc`, kujtime `#a8582a` / `#e39a66`, bem `#2b736d` / `#66c2b8`, ui uses steel.

## Type

- Wordmark: Space Grotesk 600, tracking −0.02em (already outlined in the SVGs, no font needed)
- Text: Inter
- Mono / CLI: JetBrains Mono

## Rules

- The box and tail are always ink (or paper on dark). Only the core changes per product.
- Don't add gradients, shadows or glows, and don't rotate or outline the mark.
- Minimum size: symbol 16px, horizontal lockup 20px tall.
- Clear space around the mark: at least the width of the core square on every side.
- In plain-text contexts (CLI banners, logs) write the name lowercase: `quarantine`.
