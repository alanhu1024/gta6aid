# GTA6Aid — Spoiler-Free GTA 6 Progress Tracker & Interactive Lookup Hub

**Live Web App:** [https://gta6aid.com](https://gta6aid.com)

GTA6Aid is a fast, zero-account, privacy-first companion web app built for one-handed mobile & couch use while playing *Grand Theft Auto VI* across Leonida on PS5 and Xbox Series X|S. All progress stays 100% local in `localStorage` with instant JSON backup/restore and client-side TV/screenshot OCR sync.

## Core Interactive Tools (Patch 1.0 Verified · Dec 2026)

- **[GTA 6 Untracked Cars, Standout Vehicles & Randy Wish List Finder](https://gta6aid.com/vehicles)** — Filter 20 high-demand Standout & free-roam vehicles by **No Tracker**, **4–6 Trunk Storage Slots**, and **Chapter Unlock**, plus interactive checklists for Randy's 21-Car Wish List and Wyman's 5 Classic Restorations. Popular guides: [Truffade Thrax (Free, No Tracker)](https://gta6aid.com/vehicles/truffade-thrax), [Progen Black Widow Emerus](https://gta6aid.com/vehicles/progen-black-widow-emerus), [Pfister Growler "Pink Porsche" (92665)](https://gta6aid.com/vehicles/pfister-growler), [Karin Contender ATM Winch Truck](https://gta6aid.com/vehicles/karin-contender), and [Fastest Cars With 4 Storage Slots](https://gta6aid.com/vehicles/benefactor-schafter-4-storage).
- **[GTA 6 All 34 Luxury Watch Locations & Checklist](https://gta6aid.com/watches)** — Complete `#01–#34` interactive tracker for Crowex, Novak Laurent, and B&G watches (Discovered Styles), including the missable Ocean Beach Sugar Daddy warning, safe combinations, and why luxury watches cannot be sold.
- **[GTA 6 Endings Flowchart & Best Ending Calculator](https://gta6aid.com/endings)** — Spoiler-free 5-variable ending simulator and visual branching decision tree covering *Protective Custody* (Shoot Méndez vs. Take Deal), *Swim for It* vs. *No Surrender*, Relationship tiers, all 5 Criminal Profile levels, and `$2,000,000` BuckMe Family Savings.
- **[GTA 6 100 Percent Checklist & Interactive Calculator](https://gta6aid.com/100-percent-checklist)** — Interactive weighted calculator covering all 35 official Rockstar 100% completion requirements (A Long Road Trophy) with zero login.
- **[GTA 6 Safe Codes, Door Keypads & Laptop Passwords (All 46)](https://gta6aid.com/safe-codes)** — Instant lookup across all 46 verified Leonida safes, including [Belpoint Capsized Yacht (731997)](https://gta6aid.com/safe-codes/belpoint-capsized-yacht), [Credit Check 3 Fleeca Banks](https://gta6aid.com/safe-codes/credit-check-fleeca-banks), [Alien Dream & Radio Tower Bunker](https://gta6aid.com/safe-codes/alien-base-hamlet), and [June Import & Export (Break Open)](https://gta6aid.com/safe-codes/june-import-export).
- **[GTA 6 Map Icons, Building Colors & Wanted HUD Legend](https://gta6aid.com/map-icons)** — Visual reverse-lookup for 41 HUD & map symbols, including [Blue Money HUD Icons](https://gta6aid.com/map-icons/blue-money-icon), [Yellow/Gold Stolen Car Trackers](https://gta6aid.com/map-icons/yellow-vehicle-icon), [Map Pin Expired (Kyle "Buddy?" Fix)](https://gta6aid.com/map-icons/map-pin-expired), [Criminal Profile Halo vs. Angry Face](https://gta6aid.com/map-icons/criminal-profile-halo-angry-face), and [Dark Blue vs. Light Blue Buildings](https://gta6aid.com/map-icons/map-colors-buildings).
- **[GTA 6 Spoiler-Free Mission List & 17 Chapter Missables](https://gta6aid.com/missions)** — Track all 91 story missions, [17 chapter-expiring missable jobs](https://gta6aid.com/missions/missables), and [secret unmarked easter-egg missions](https://gta6aid.com/missions/secret-missions).
- **[GTA 6 PS5 & Xbox Cheat Codes (61 Unlocks)](https://gta6aid.com/cheats)** & **[Camera / Screenshot OCR Auto-Sync](https://gta6aid.com/sync-progress)**.

## Open Reference Datasets (`data/`)

- [`data/100-percent-weights.json`](./data/100-percent-weights.json) — Structured breakdown of the 4 official GTA 6 100% completion categories and weights.
- [`data/tracker-tiers-and-endings.json`](./data/tracker-tiers-and-endings.json) — Open JSON schema for GTA 6's 3-tier vehicle tracker rules, 5 Criminal Profile levels, and Chapter 5 ending conditions.

## Privacy & Architecture

- **Zero Accounts / Zero Cloud Tracking of Save Data:** Progress state (`gta6aid_state_v1`) lives exclusively in browser `localStorage`.
- **100% Client-Side OCR:** TV photo & console screenshot recognition runs in-browser with canvas contrast inversion + Tesseract.js WASM.
- **Edge Static Delivery:** Built with Astro 5 static generation (132 canonical URLs) and served globally via Cloudflare Workers Assets.

## License

MIT License — Documentation & open schemas are open source. *Grand Theft Auto VI* and related marks belong to Rockstar Games / Take-Two Interactive Software, Inc.

## Printable Quick-Reference Mirrors

- **GTA 6 No-Tracker Supercars, Frunk Storage, 34 Watches & Safe Codes Sheet:** https://telegra.ph/GTA-6-No-Tracker-Supercars-Frunk-Storage-34-Luxury-Watches--Safe-Codes-Reference-12-07
- **v1.2.0 Consolidated Release Notes:** https://github.com/alanhu1024/gta6aid/releases/tag/v1.2.0
- **Interactive HTML5 Mini-Checklist on itch.io:** https://alanhu1024.itch.io/gta6aid
- **Astro 5 Programmatic SEO Architecture Case Study (Hashnode):** https://alanhu1024.hashnode.dev/why-consolidating-45-thin-programmatic-pages-improved-our-astro-5-gaming-tool-s-google-indexing
