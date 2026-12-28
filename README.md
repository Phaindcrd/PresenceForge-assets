# PresenceForge Assets

Public artwork and animated GIF catalog used by [PresenceForge](https://github.com/Phaindcrd/PresenceForge) Discord Rich Presence presets and templates, served over HTTPS via GitHub Pages.

## Repository Layout

- `manifest.json` — Machine-readable catalog (`schemaVersion: 1`) listing all 46 baseline static PNG keys, owner-supplied PNG frames, and curated animated GIFs with verified dimensions, frame counts, file sizes, SHA-256 hashes, categories, and preset bindings.
- `assets/tpl_*.png` — Baseline 46 built-in PNG artwork files and small-image badges.
- `assets/cpk_*.png` — Owner-uploaded *Cosmic Princess Kaguya!* (`超かぐや姫！`) static frames.
- `assets/gif/<category>/*.gif` — Animated GIF artwork organized by aesthetic category (`anime`, `cybercore`, `eboy-egirl`, `emo-gothic`, `gaming`, `lofi-dreamcore`, `rhythm-indie`, `romantic-soft`).

## Public Base URLs

- Manifest: `https://phaindcrd.github.io/PresenceForge-assets/manifest.json`
- Assets: `https://phaindcrd.github.io/PresenceForge-assets/assets/<relative-path>`

## Scope

This repository hosts public artwork and metadata only. It does not contain application source code, APKs, credentials, tokens, or proprietary Discord SDK binaries.
