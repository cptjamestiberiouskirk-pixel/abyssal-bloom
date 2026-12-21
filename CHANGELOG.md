# Changelog

All notable changes to **Abyssal Bloom** are documented in this file.

## [Unreleased]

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
