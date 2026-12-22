# Changelog

All notable changes to **Abyssal Bloom** are documented in this file.

## [Unreleased]

## [1.1.0] - 2026-12-22

### Changed
- Upgraded `assets/home.svg` and `assets/chat-backdrop.svg` to hybrid CSS-animated SVGs embedding photorealistic alpha-matted RGBA WebP jellyfish sprites (`<= 512 KiB`, zero external dependencies, `prefers-reduced-motion: reduce` support), with broad feathered volumetric caustic rays and sparse parallax marine snow.
- Deepened pelagic dark surfaces (`#060D16` background, `#040911` sidebar, `#0B1724` card, `#0F2032` cardStrong, `#E6F3F8` foreground) and updated `assets/chat-column.svg` veil to `#060D16`, raising minimum WCAG 2.1 contrast across all pairings to `5.05:1`.
- Upgraded `assets/logo.svg` to a photorealistic jellyfish medallion and refreshed `docs/home-preview.png` and `docs/chat-preview.png` with Kyoto-style UI previews (`Abyssal Bloom v1.1.0`).

### Added
- Rendered Home and Chat theme previews (`docs/home-preview.png`, `docs/chat-preview.png`) embedded in `README.md`.

## [1.0.0] - 2026-12-21

### Added
- Initial release of the **Abyssal Bloom** dark theme plugin (`themes/abyssal-bloom.json`) for Antigravity App v2.42.0+.
- Verified deep-sea bioluminescent palette (`#07111C` background, `#050C15` sidebar, `#0D1C2B` card, `#112438` cardStrong, `#E4F2F7` foreground, `#38E8D8` primary, `#041A1C` primaryForeground, `#FF85B3` codeForeground, `#62F2E6` link, `#C29BFF` keyword) and all 18 Prism syntax tokens at `>= 4.82:1` contrast across `background`, `card`, and `cardStrong`.
- Vector bioluminescent jellyfish medallion icon (`assets/logo.svg`).
- Pure CSS-animated SVG wallpapers with `prefers-reduced-motion: reduce` support and zero external network dependencies:
  - `assets/home.svg` (`wallpapers.home`)
  - `assets/chat-backdrop.svg` (`wallpapers.chat`)
  - Stretch-safe `assets/chat-column.svg` (`wallpapers.chatColumn`, `preserveAspectRatio="none"`)
- Plugin manifest (`plugin.json`), documentation (`README.md`), MIT license (`LICENSE`), and `.gitignore`.
