# GTA6Aid — Spoiler-Free GTA 6 Progress Tracker & Quick Lookup Hub

**Live Web App:** [https://gta6aid.com](https://gta6aid.com)

GTA6Aid is a fast, zero-account, privacy-first companion web app built for one-handed mobile & couch use while playing *Grand Theft Auto VI* across Leonida on PS5 and Xbox Series X|S. All progress stays 100% local in `localStorage` with instant JSON backup/restore and client-side TV/screenshot OCR sync.

## Core Interactive Tools

- **[GTA 6 Spoiler-Free Mission List & Chapter Missables Tracker](https://gta6aid.com/missions)** — Track all 91 main story missions across 5 chapters, [17 chapter-expiring missable jobs](https://gta6aid.com/missions/missables), and [secret/unmarked easter-egg missions](https://gta6aid.com/missions/secret-missions) with automatic chapter spoiler blur.
- **[GTA 6 100% Completion Checklist & Calculator](https://gta6aid.com/100-percent-checklist)** — Interactive weighted calculator covering all 35 official Rockstar 100% completion requirements (Missions 55%, Collectibles & Strangers 20%, World Events 15%, Leisure Activities 10%).
- **[GTA 6 Safe Codes, Door Keypads & Laptop Passwords Lookup](https://gta6aid.com/safe-codes)** — Instant search across all 44 verified Leonida safes, garage keypads, and terminal passwords with spoiler-guarded combinations and environmental clue breakdowns.
- **[GTA 6 Map Icons, Building Colors & Wanted HUD Legend](https://gta6aid.com/map-icons)** — Visual reverse-lookup by color dot and symbol shape, including [yellow/gold stolen car tracker icons](https://gta6aid.com/map-icons/yellow-vehicle-icon), [dark blue vs. light blue map building colors](https://gta6aid.com/map-icons/map-colors-buildings), [blue house money HUD icons](https://gta6aid.com/map-icons/blue-money-icon), and [white dots on the minimap](https://gta6aid.com/map-icons/white-dots-on-map).
- **[GTA 6 PS5 & Xbox Cheat Codes + 61 Unlock Challenges](https://gta6aid.com/cheats)** — Switch between PS5 (`L1`/`R1`) and Xbox (`LB`/`RB`) D-pad button prompts with trophy/save impact warnings.
- **[Camera / Screenshot OCR Auto-Sync](https://gta6aid.com/sync-progress)** — Snap a photo of your TV's Pause Menu (`Stats -> 100% Checklist` or `Brief -> Mission Log`) to auto-check completed items locally in your browser via WebAssembly OCR (zero server uploads).

## Open Reference Dataset (`data/`)

- [`data/100-percent-weights.json`](./data/100-percent-weights.json) — Structured breakdown of the 4 official GTA 6 100% completion categories and weights.

## Privacy & Architecture

- **Zero Accounts / Zero Cloud Tracking of Save Data:** Progress state (`gta6aid_state_v1`) lives exclusively in browser `localStorage`.
- **100% Client-Side OCR:** TV photo & console screenshot recognition runs in-browser with canvas dark-UI contrast inversion + Tesseract.js WASM.
- **Edge Static Delivery:** Built with Astro static generation and served globally via Cloudflare Workers Assets.

## License

MIT License — Documentation & open schema reference for [gta6aid.com](https://gta6aid.com).
