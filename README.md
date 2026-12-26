# SwitchedGames

> **Notice:** NARBE House, NARBE Foundation, SwitchedGames, and Benny's Hub are not affiliated with any cryptocurrency or crypto token. We accept donations only through official campaigns listed on our official websites.

This repository contains the SwitchedGames catalog and website. Game cards link to each game's own address (`https://narbehouse.github.io/<repo>/`); the game source, licenses and detailed credits live in each game's repository under https://github.com/NARBEHOUSE.

Benny’s Hub is the authoritative source for game thumbnails and launch paths, recorded in `apps/games/games.json` in the [bennyshub repository](https://github.com/NARBEHOUSE/bennyshub/blob/main/apps/games/games.json). Both the NARBE House and SwitchedGames indexes are showcases of that catalog. SwitchedGames cards, Details images and the hero poster use the published Hub image URLs directly; do not copy game thumbnails into this repository. Replace a thumbnail in the Hub to update every showcase that uses its canonical URL. Site-specific branding and switch-kit photography remain local.

## Switch guidance

Point players to [Hub Settings](https://narbehouse.github.io/bennyshub/#settings) for Switch buttons, Scanning and Display. Space and Enter are the defaults. Keep the How the Hub works instructions, the About page, and any control notes consistent with the [Hub guide](https://narbehouse.github.io/developer-guide.html). For offline play, send players to **Install, offline, Companion & data → Download for offline play** in the Hub. Wait for **Ready offline** and launch from that Hub on the same device. The catalog links open games online. Games work without Companion.

A choice in the switch scan needs a visible, spoken, Cancel-first warning if it leaves switch control, including when clicked or tapped. Test Cancel, Back, Escape and return to the same choice, then intercept deliberate confirmation. Ordinary links outside scanning, including footer links, open directly.

Edit both the static card and the entry in `#game-data` when changing a description.

## Game badges

Set dates in the game's entry in `#game-data` in `index.html`. Use `YYYY-MM-DD` and keep the original `added` date. When a revised game goes live, set `updated` to that release date. For the next update, replace just the `updated` date.

The catalog checks the visitor's local date when the page loads. **NEW GAME** takes priority for the first 30 calendar days after listing, including launch day. **UPDATED** appears on older games for 30 calendar days including the update day. For example, `"updated": "2026-12-15"` shows **UPDATED** through January 13, 2027. Badges expire automatically. Missing, invalid and future dates are ignored.

The default order uses the most recent valid date on each game, including after a badge expires. Ties keep their catalog order. Games without a valid date come last. A–Z, Z–A and Recently played keep their own ordering.
