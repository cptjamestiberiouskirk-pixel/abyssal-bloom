# Abyssal Bloom

A deep-sea bioluminescent dark theme for Antigravity App (v2.42.0+) — velvety pelagic slate-navy surfaces illuminated by aqua, coral-pink, and violet accents, paired with hybrid CSS-animated SVG wallpapers embedding photorealistic alpha-matted bioluminescent jellyfish sprites for Home and Chat.

## Verified Palette & Contrast

- **Mode:** Dark (`themes/abyssal-bloom.json`)
- **Core Surfaces:**
  - `background`: `#060D16`
  - `sidebar`: `#040911`
  - `card`: `#0B1724`
  - `cardStrong`: `#0F2032`
- **Core Typography & Accents:**
  - `foreground`: `#E6F3F8` (**17.22:1** on `background`, **15.95:1** on `card`, **14.56:1** on `cardStrong`)
  - `primary`: `#38E8D8` with `primaryForeground`: `#041A1C` (**11.71:1** contrast)
  - `codeForeground`: `#FF85B3`
  - `link`: `#62F2E6`
  - `keyword`: `#C29BFF`
- **WCAG Contrast Verification:** All text, status (`success`, `warning`, `error`), and 18 Prism syntax tokens meet or exceed **5.05:1** across `background` (minimum `5.96:1`), `card` (minimum `5.53:1`), and `cardStrong` (minimum `5.05:1`).

## Hybrid Animated SVG Wallpapers

All wallpaper assets remain self-contained `<svg>` files (`<= 512 KiB` each) using pure inline CSS `@keyframes` with zero JavaScript, zero external URLs, zero `feGaussianBlur` filters, and `@media (prefers-reduced-motion: reduce)` fallbacks:

- **`assets/home.svg` (`wallpapers.home`)**: Deep pelagic water column framed above the Home vertical fade mask — broad zero-hard-edge volumetric aqua-teal and violet caustic rays, sparse parallax drifting marine snow with twinkling micro-bokeh motes, and an asymmetrical triangle of 3 photorealistic alpha-matted RGBA WebP jellyfish sprites (aqua hero, coral-pink/violet midground, and deep background teal-cyan) with gentle CSS float, bell-breathing pulse, and ambient halos.
- **`assets/chat-backdrop.svg` (`wallpapers.chat`)**: Peripheral two-flank composition reusing the 3 inline WebP sprites once via `<defs>` + `<use>` across 5 flanking jellyfish (all anchors strictly `x <= 360` or `x >= 1240`), with flanking volumetric caustic rays and marine snow masked down to ~7% across the central reading corridor (`x = 410..1190`).
- **`assets/chat-column.svg` (`wallpapers.chatColumn`)**: Stretch-safe (`preserveAspectRatio="none"`) feathered `#060D16` reading-column veil with soft outer bioluminescent edge washes and vertical gutter hairlines so assistant prose, inline code, and fenced code blocks remain crisp at any window width.
- **`assets/logo.svg`**: Photorealistic aqua jellyfish thumbnail embedded inside a rounded abyssal medallion with an aqua-to-violet gradient border.

## Installation

### From GitHub via Antigravity CLI

```pwsh
agy plugin install https://github.com/cptjamestiberiouskirk-pixel/abyssal-bloom
```

### From a Local Clone

```pwsh
agy plugin install .
```

## Applying & Switching in Antigravity App

1. Open **Plugins > Installed > Abyssal Bloom** and click **Apply** under **Themes**.
2. Open **New chat** (Home) and any conversation (Chat) to preview the animated wallpapers.
3. To switch themes or revert to `Default` at any time, go to **Settings > Appearance > Preset**.

## Local Validation

Validate the plugin manifest, theme schema, and assets strictly from the repository root:

```pwsh
agy plugin validate --strict .
```

## Previews

*Rendered previews using the bundled `themes/abyssal-bloom.json` palette and `assets/*.svg` wallpapers with Antigravity's Home fade mask and Chat reading-column layout:*

### Home View

![Abyssal Bloom Home preview](docs/home-preview.png)

### Chat View

![Abyssal Bloom Chat preview](docs/chat-preview.png)

## License

Licensed under the [MIT License](LICENSE).
