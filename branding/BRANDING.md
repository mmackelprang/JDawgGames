# JDawg Games — brand guide

**Proposed display name:** JDawg Games
**Tagline:** *Insert coin. Made with love by Grandpa.*

## Why this name

Keep it — the name *is* the story (Jonathan's arcade, built by Grandpa Mark). Branding effort
goes into giving it a proper arcade marquee identity instead of a plain README.

**Alternates considered:** *JDawg Arcade* (slightly stronger place-feel — worth considering if
the collection ever gets a landing page styled as a cabinet marquee).

## The mark

A neon joystick — pink ball-top, cyan stick, one cyan button — with a four-pixel gold starburst:
the coin-flash when a game starts. Synthwave neon on deep purple, the palette of every arcade
carpet ever made.

## Palette

| Color | Hex | Role |
|---|---|---|
| Midnight Purple | `#1A0B2E` | Background / primary brand color |
| Neon Pink | `#FF2E88` | Joystick, headings, accents |
| Electric Cyan | `#00E5FF` | Stick, buttons, links |
| Coin Gold | `#FFD54F` | Starburst, scores, highlights |

## Voice

Arcade voice, all caps welcome: HIGH SCORE, PRESS START, PLAYER 1. A landing page index of the
games styled as cabinet marquees would make this collection feel like a real arcade.

## Files in this directory

| File | Use |
|---|---|
| `logo.svg` | Full lockup (mark + wordmark + tagline) for README headers and docs |
| `favicon.svg` | Square app mark, scales from 16px to full size |
| `favicon.ico` | Legacy multi-size favicon (16/32/48) for browsers that want `.ico` |
| `favicon-32.png` | 32px PNG favicon |
| `apple-touch-icon.png` | 180px iOS home-screen icon |
| `icon-512.png` | Large raster for app manifests, social cards, stores |

### Wiring the favicon into a web page

```html
<link rel="icon" href="/branding/favicon.svg" type="image/svg+xml">
<link rel="icon" href="/branding/favicon.ico" sizes="16x16 32x32 48x48">
<link rel="apple-touch-icon" href="/branding/apple-touch-icon.png">
```

### README header

```markdown
<p align="center"><img src="branding/logo.svg" alt="JDawg Games" width="520"></p>
```

## Typography

Wordmark: **Montserrat Bold** (falls back to Segoe UI / system sans). Body text: the platform
default sans. For code-adjacent surfaces, any monospace at hand — the brand doesn't pin one.

The logo's wordmark is live SVG text, so it renders with whatever sans is installed; if you want
it pixel-identical everywhere, convert the text to outlines in any SVG editor and re-save.

## Dark and light backgrounds

The tile carries its own background, so both `logo.svg` and `favicon.svg` work unchanged on
light or dark pages. The wordmark in `logo.svg` is dark ink — on a dark page, either rely on the
tile alone (use `favicon.svg`) or restyle the two `<text>` fills to `#F0F2F5`.

---
*Generated as a proposal — names, colors, and marks are suggestions to accept, tweak, or reject.*
