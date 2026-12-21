# Abyssal Bloom

A deep-sea bioluminescent dark theme for Antigravity App (v2.42.0+) — abyssal slate-navy surfaces illuminated by aqua, coral-pink, and violet accents, paired with pure CSS-animated SVG wallpapers for Home and Chat.

## Verified Palette & Contrast

- **Mode:** Dark (`themes/abyssal-bloom.json`)
- **Core Surfaces:**
  - `background`: `#07111C`
  - `sidebar`: `#050C15`
  - `card`: `#0D1C2B`
  - `cardStrong`: `#112438`
- **Core Typography & Accents:**
  - `foreground`: `#E4F2F7` (**16.59:1** on `background`, **15.06:1** on `card`, **13.76:1** on `cardStrong`)
  - `primary`: `#38E8D8` with `primaryForeground`: `#041A1C` (**11.71:1** contrast)
  - `codeForeground`: `#FF85B3`
  - `link`: `#62F2E6`
  - `keyword`: `#C29BFF`
- **WCAG Contrast Verification:** All text, status (`success`, `warning`, `error`), and 18 Prism syntax tokens meet or exceed **4.82:1** across `background` (minimum `5.81:1`), `card` (minimum `5.27:1`), and `cardStrong` (minimum `4.82:1`).

## Animated SVG Wallpapers

All wallpaper assets use pure inline CSS `@keyframes` inside `<svg>` with zero JavaScript, zero external URLs, and `@media (prefers-reduced-motion: reduce)` fallbacks:

- **`assets/home.svg` (`wallpapers.home`)**: Deep-sea water column framed above the Home vertical fade mask — swaying aqua and violet caustic light rays, drifting marine snow, distant seamount silhouettes, and glowing swimming jellyfish.
- **`assets/chat-backdrop.svg` (`wallpapers.chat`)**: Peripheral two-flank composition keeping the center reading corridor (`x = 410..1190`) serene while swaying caustic rays, marine snow, plankton motes, and glowing swimming jellyfish frame the left and right flanks.
- **`assets/chat-column.svg` (`wallpapers.chatColumn`)**: Stretch-safe (`preserveAspectRatio="none"`) feathered `#07111C` reading-column shield with soft outer bioluminescent edge washes and vertical gutter hairlines so assistant prose, inline code, and fenced code blocks remain crisp at any window width.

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
