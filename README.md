# PresenceForge Assets

Public artwork CDN hosted via GitHub Pages for [PresenceForge](https://github.com/Phaindcrd/PresenceForge).

## Live Base URLs

- **Assets root:** `https://phaindcrd.github.io/PresenceForge-assets/assets/`
- **Machine-readable manifest:** `https://phaindcrd.github.io/PresenceForge-assets/manifest.json`

## Catalog Summary (131 Validated Assets)

| Collection | Directory | Count | Format | Purpose |
| :--- | :--- | ---: | :--- | :--- |
| **Animated Anime GIFs** | `assets/gif/<category>/` | 53 | Animated GIF (≤ 8 MiB) | Rich Presence animated large artwork across 10 aesthetic categories |
| **Static Anime Artwork** | `assets/anime/` | 16 | 512×512 PNG | High-clarity static anime scenes for non-GIF aesthetic templates |
| **Small Status Badges** | `assets/badge/` | 14 | 256×256 PNG | Crisp circular bottom-right `small_image` status icons for Discord RP |
| **Baseline Built-in Templates** | `assets/tpl_*.png` | 46 | 256×256 PNG | Immutable baseline template icons for backwards compatibility |
| **Legacy Owner Frames** | `assets/cpk_*.png` | 2 | PNG | Retained for saved-preset backwards compatibility |

## Validation

Every asset and `manifest.json` entry is validated for SHA-256 uniqueness, dimensions, animation frame count, file-size budget, and safe relative paths using `validate_assets_manifest.py` from the main PresenceForge repository.
