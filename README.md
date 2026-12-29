# PresenceForge Assets

Public artwork CDN hosted via GitHub Pages for [PresenceForge](https://github.com/Phaindcrd/PresenceForge).

## Live Base URLs

- **Assets root:** `https://phaindcrd.github.io/PresenceForge-assets/assets/`
- **Machine-readable manifest:** `https://phaindcrd.github.io/PresenceForge-assets/manifest.json`

## Catalog Summary (217 Validated Assets)

All synthetic generated `tpl_*` and `badge_*` placeholder graphics have been removed. Every hosted file is an authentic animated GIF, museum public-domain masterpiece, real photograph, or curated illustration.

| Collection | Directory | Count | Format | Purpose |
| :--- | :--- | ---: | :--- | :--- |
| **Animated GIFs** | `assets/gif/<category>/` | 85 | Animated GIF (<= 8 MiB) | Rich Presence animated artwork across 10 aesthetic categories |
| **Fine Art & Photography** | `assets/curated/` | 54 | 512x512 PNG | Museum public-domain fine art (The Met / Cleveland Museum CC0) & curated photography for Gaming, Music, Painting, Cinema, and Books |
| **Curated Small Artwork** | `assets/curated-small/` | 16 | 256x256 PNG | Real photography close-ups for Discord `small_image` overlays |
| **Static Anime Artwork** | `assets/anime/` | 36 | 512x512 PNG | High-clarity static anime scenes for non-GIF aesthetic templates |
| **Character Portraits** | `assets/avatar/` | 24 | 256x256 PNG | Crisp character portrait close-ups for Discord `small_image` overlays |
| **Owner Frames** | `assets/cpk_*.png` | 2 | PNG | Retained for saved-preset backwards compatibility |

## Validation

Every asset and `manifest.json` entry is verified for SHA-256 uniqueness, dimensions, animation frame count, file-size budget, safe relative paths, and zero synthetic `tpl_*`/`badge_*` entries using `validate_assets_manifest.py` from the main PresenceForge repository.
