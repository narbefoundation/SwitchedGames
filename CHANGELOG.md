# Changelog

## 2026-12-08 - Add NARBE A Maze In Stories

- Add the story maze game to the visible cards (first) and the Details/search data, category Puzzle, Word & Memory, `added` 2026-12-08 so the automatic NEW GAME badge shows for 30 days. The collection now contains 41 games.
- It is published from its own repository, like Ben's Food Court, so the card and Details link to narbehouse.github.io/a-maze-in-stories/. The picture is the canonical Hub one, narbehouse.github.io/bennyshub/images/games/narbeamazeinstories.png (stamp ?v=a7dfe1bb4eb1, the first 12 hex of its SHA-256); no local thumbnail copy. The game and the picture were already live on narbehouse.github.io.
- The card description is the one in Benny's Hub. Robot Baseball's picture now loads lazily, since it is no longer the first card.
- The side bar's typed-in numbers (All games and Puzzle, Word & Memory) are updated too; showcase.js recounts them when the page loads.
- Changed files: index.html and CHANGELOG.md. Website-only listing update; Electron port: NO. Requested by the owner.

## 2026-12-08 - Two games with their own licenses; "free, with public code"

- Ben's Food Court and NARBE A Maze In Stories now each have their own community license (free to play and source-available: the code may be used in free projects, their characters and stories belong to NARBE, and nobody may charge for them). The rest of the collection stays MIT.
- The about page, home page, footers, crypto statement and support pop-up no longer say that everything is open source. They say the games are free, that most of the collection is open source, or that its source is on GitHub. The Terms page names the two games and their licenses.
- Changed files: aboutus.html, index.html, crypto-statement/index.html, support-modal.js and terms.html. Website only; Electron port: NO. Requested by the owner.

## 2026-11-30 - Add Robot Baseball

- Add the new 3D robot baseball game to the visible cards (first) and the Details/search data, category Sports, `added` 2026-11-30 so the automatic NEW GAME badge shows for 30 days. The collection now contains 40 games.
- It is published on the main site like Robot Football, so the card and Details link to narbehouse.github.io/bennyshub/apps/games/ROBOTBASEBALL/index.html. The picture is the canonical Hub one, narbehouse.github.io/bennyshub/images/games/robotbaseball.png (stamp ?v=56552c38517b, the first 12 hex of its SHA-256); no local thumbnail copy. The narbehouse.github.io release that adds the game and the picture goes out first.
- The side bar's typed-in numbers (All games and Sports) are updated too; showcase.js recounts them when the page loads.
- Changed files: index.html and CHANGELOG.md. Website-only listing update; Electron port: NO. Publication requested by the owner.

## 2026-11-28 - Who does what: NARBE Foundation and NARBE House

- The owner clarified the roles: NARBE Foundation runs the free Adaptive Switch Kit Program, keeps a list of resources, hosts a Discord community for ideas and collaboration, and puts some resources toward the shared infrastructure that keeps SwitchedGames free and open source (AI tools for open-source game development, improvements to shared website assets). Paid partnerships and sponsorships are with NARBE House (NARBE LLC) only, and nothing on the site may read as Foundation money going to NARBE House.
- The Foundation card no longer says "Contact us for partnerships, programs, or more information"; it says what the Foundation does and that partnerships and sponsorships are with NARBE House. "Partner With Us" is now "Partner With NARBE House" and says SwitchedGames is built by NARBE House.
- The donation text, About's Foundation card and the support pop-up (support-modal.js, which said a gift "pays for the tools we use to build these games") describe what donations fund in those terms; About no longer mentions micro grants to aligned organizations.
- Changed files: index.html, aboutus.html, support-modal.js and CHANGELOG.md. Website only; Electron port: NO. Requested by the owner.

## 2026-11-28 - Consistency pass: All games count, card labels, one description per game, names

- All games in the side bar said 32 with 39 games (the earlier fix counted only the categories). showcase.js now counts it from the game data too, and the page says 39.
- Five cards showed fewer categories than they are filed under (NARBE Racer, Benny's Ballista, Benny's Fish Mystery, Benny's Mega Slot, and Sphere Splash said "Strategy" for "Strategy & Board"). The page is corrected, and showcase.js now writes each card's category line from its data, like the filters.
- Each game now has one description, the same on its card, in the Details/search data and in Benny's Hub (120 characters at most). The cards no longer name other companies' games (Peggle, Battleship, Simon Says, See 'n Say).
- "Benny's Chess & Checkers" is now "Benny's Chess and Checkers", as in Benny's Hub.
- "NARBE House" in ordinary text (seven places on the home page, five on About, and the footer link on Privacy and Terms); "NARBE LLC" stays only in legal lines: the copyright and "a product of" lines, the sponsorship disclosure, and the Privacy and Terms pages.
- Benny's Fish Mystery's Details note no longer calls it a pilot still in development; it describes the game.
- Checked with an audit of every card against its data and Benny's Hub, every count, the category lists, local files and anchors, and every narbehouse.github.io and switchedgames.org link and picture live (all load).
- Changed files: index.html, aboutus.html, privacy.html, terms.html, showcase.js and CHANGELOG.md. Website only; Electron port: NO. Requested by the owner.

## 2026-11-28 - Side bar category counts follow the games

- The numbers beside each category in the side bar were typed into the page in October and never updated as games were added: Cause & Effect showed 6 (12 games) and Simulation 1 (5 games). showcase.js now counts each category from the game data when the page loads, so a new game is counted automatically, and the numbers in the page are corrected for the moment before the script runs.
- Changed files: index.html, showcase.js and CHANGELOG.md. Website only; Electron port: NO. Reported by the owner.

## 2026-11-28 - Add NARBE Color Splash

- Add the new coloring game to the visible cards (first) and the Details/search data, category Cause & Effect, `editor` true (its Page Maker draws new pages, so it shows under Game editors), `added` 2026-11-28 so the automatic NEW GAME badge shows for 30 days. The collection now contains 39 games.
- It is published from its own repo, so the card and Details link to narbehouse.github.io/color-splash/. The picture is the canonical Hub one, narbehouse.github.io/bennyshub/images/games/narbecolorsplash.png (stamp ?v=bbd12f972299, the first 12 hex of its SHA-256); no local thumbnail copy. The game repo and the narbehouse.github.io release that adds the picture go out first.
- Changed files: index.html and CHANGELOG.md. Website-only listing update; Electron port: NO. Publication requested by the owner.

## 2026-11-21 - Robot Football description mentions the commentary

- Robot Football now has live broadcast commentary (announcer Penny Sparks, robot commentator CAL-9000 and the stadium announcer), so its card text and its Details/search description (both kept identical) now say so. Category, picture and link are unchanged.
- Changed files: index.html and CHANGELOG.md. Website-only listing update; Electron port: NO. Requested by the owner.

## 2026-11-20 - Add NARBE Space Explorer

- Add the new space exploration game to the visible cards (first) and the Details/search data, categories Simulation and Cause & Effect, `added` 2026-11-20 so the automatic NEW GAME badge shows for 30 days. The collection now contains 38 games.
- The card and Details image use the canonical Hub picture, narbehouse.github.io/bennyshub/images/games/narbespaceexplorer.png (stamp ?v=c43395643170, the first 12 hex of its SHA-256); no local thumbnail copy. The game and its picture arrive with the narbehouse.github.io release that adds them, so that release goes out first.
- Changed files: index.html and CHANGELOG.md. Website-only listing update; Electron port: NO. Publication requested by the owner.

## 2026-11-18 - Add Ben's Food Court

- Add the food court game to the visible cards (first) and the Details/search data, category Simulation, `added` 2026-11-18 so the automatic NEW GAME badge shows for 30 days. The collection now contains 37 games.
- It is published from its own repo, so the card and Details link to narbehouse.github.io/bens-food-court/. The picture is the canonical Hub one, narbehouse.github.io/bennyshub/images/games/bensfoodcourt.png (stamp ?v=f317f620a59d, the first 12 hex of its SHA-256); no local thumbnail copy.
- Changed files: index.html and CHANGELOG.md. Website-only listing update; Electron port: NO. Publication requested by the owner.

## 2026-11-17 - Add NARBE Build n Ride

- Add the new toy-train game to the visible cards (first) and the Details/search data, categories Simulation and Cause & Effect, `added` 2026-11-17 so the automatic NEW GAME badge shows for 30 days. The collection now contains 36 games.
- The card and Details image use the canonical Hub picture, narbehouse.github.io/bennyshub/images/games/narbebuildnride.png (stamp ?v=f7cfebf580ea, the first 12 hex of its SHA-256); no local thumbnail copy. The game and its picture arrive with the narbehouse.github.io release that adds them, so that release goes out first.
- Changed files: index.html and CHANGELOG.md. Website-only listing update; Electron port: NO. Publication requested by the owner.

## 2026-11-15 - Support dialog: NARBE House section reworded

- support-modal.js: the NARBE House section heading is now "Make Games with NARBE House" (was "Built by NARBE House"), and its paragraph reads "Switched Games is made by NARBE House, our small family business. If you have an idea for a game, want to learn how we build them, or would like to create one with us for someone you know or your organization, we'd love to hear from you." The Build With NARBE House and Build for One Award buttons, links and behavior are unchanged.
- Changed files: support-modal.js, CHANGELOG.md. Electron port: NO.

## 2026-11-12 - Children's privacy section; Analytics ad signals off

- aboutus.html, crypto-statement/index.html, showcase.js: the Google Analytics config now sets `allow_google_signals: false` and `allow_ad_personalization_signals: false`, matching Benny's Hub. Analytics still loads on the same pages and still counts visits.
- privacy.html: new "Children's privacy" section. It says the games need no account and ask for no contact details; we don't knowingly collect personal information from children under 13; the forms are for adults (a child's level should be sent by a parent, guardian or teacher); a parent can ask for deletion; and the Hub's YouTube Search is not made for children under 13. The Analytics paragraph now says Google signals and ad personalization are off and the site shows no ads. "Families and policy updates" became "Policy updates". Last updated: November 12, 2026.
- Changed files: aboutus.html, crypto-statement/index.html, showcase.js, privacy.html, CHANGELOG.md. Electron port: NO.

## 2026-11-11 - Switch Stories links to its new address

- index.html: the Switch Stories card (picture link and title link) and its game-data url now open https://narbehouse.github.io/switch-stories/, the game's own GitHub Pages site (it left narbehouse.github.io/bennyshub/apps/games/NARBESWITCHSTORIES/, which no longer exists). The card id NARBESWITCHSTORIES is unchanged, so saved favorites and played marks carry over. Search, details and the NEW badge read the same game data.
- Changed files: index.html, CHANGELOG.md. Electron port: NO.

## 2026-11-11 - Support dialog: clearer Foundation paragraph

- support-modal.js: the Support NARBE Foundation paragraph now reads "NARBE Foundation is our nonprofit. Your gift sends free switches and USB switch interface adapters to people who need them, and pays for the tools we use to build these free, open-source games." It names the adapter correctly and removes the repeated wording. Buttons, links and behavior are unchanged.
- Changed files: support-modal.js, CHANGELOG.md. Electron port: NO.

## 2026-11-11 - Support dialog: donation wording and button label

- support-modal.js: the Support NARBE Foundation paragraph now ends "Your gift sends free switch kits to people who need them and helps us keep building new free games." in place of "Without your support, we can't keep these programs going."
- The Givebutter button reads "Support Kits and Games" (was "Donate on Givebutter"). It still links to https://givebutter.com/donate-narbe in a new tab; its accessible name is the new label plus the existing "(opens in a new tab)" hint. Switch Kit Program and all other links, styles and behavior are unchanged.
- Changed files: support-modal.js, CHANGELOG.md. Electron port: NO.

## 2026-11-11 - Build for One Award link in the support dialog

- support-modal.js: an "Apply for the Build for One Award" button next to Build With NARBE House, linking straight to the award's Google Form (forms.gle/QhVt7WhoQKe6ozkp9) in a new tab. Following it marks the dialog as seen, like the other links.
- Changed files: support-modal.js, CHANGELOG.md. Electron port: NO.
- Verification (Playwright): correct link and new tab; keyboard order Donate, Switch Kit, Build With NARBE House, Award, Continue, Close, each with a visible outline; dialog fits at 1280, 768, 375 and 320 px wide, scrolling inside on small screens; no page errors.

## 2026-11-11 - Automatic NEW GAME badge; New concept tags removed

- Every game in the #game-data list now has an `added` date (YYYY-MM-DD): the date of the commit that first listed it on SwitchedGames.org (`git log --reverse -S <id> -- index.html`). The 8 games that had a manual NEW GAME tag each map to one clear commit: Build n Bash 2026-11-05; Loops and Switch Songs 2026-10-25; Glow Pop and Switch Stories 2026-10-22; Chasing Rainbows 2026-10-17; Pet Pals and Magic Button 2026-10-13.
- All manual `game-status` badges are removed. showcase.js adds the same NEW GAME badge (same element, class and position) at page load when a game's added date is less than `NEW_BADGE_DAYS` (30, top of showcase.js) days before the visitor's local date. Day 0 is the added date; the badge goes away on day 30.
- New concept: badges removed from Sphere Splash, Ballista and Fish Mystery, `concept` set to false, the Details " · New concept" suffix and the New concepts filter toggle removed. The Details notes for Ballista and Fish Mystery are unchanged.
- To list a new game, give it `"added":"YYYY-MM-DD"` in #game-data; no badge markup needed.
- Changed files: index.html, showcase.js, CHANGELOG.md. Electron port: NO.
- Verification (Playwright clock): Build n Bash shows the badge on 2026-11-11 and on days 0 and 29, not on day 30 or later; Benny's Football (2026-06-05) shows none today and did 15 days after it was added; with NEW_BADGE_DAYS = 7 only Build n Bash is badged on 2026-11-11. Search, Details and the support dialog still work; no page errors.

## 2026-11-11 - Replace the crypto notice pop-up with a support dialog

- Remove the cryptocurrency notice pop-up (crypto-statement/modal.js and its loaders in showcase.js and aboutus.html). The official statement page and every footer link to it are unchanged.
- New support-modal.js dialog on the homepage and About page: Support NARBE Foundation (Donate on Givebutter, Switch Kit Program) and Built by NARBE House (Build With NARBE House), with a full-width Continue to Games button. Shown once per browser session; closing it (Continue, X, Escape or backdrop) or following one of its links sets the session cookie `switchedgames-support-dialog-seen` (no expiry; SameSite=Lax, Secure on HTTPS), so refreshes and other tabs skip it and it returns after the browser is fully closed and reopened. Focus moves to the heading on open, Tab stays inside, and the page regains focus on close. Styles appended to showcase.css.
- privacy.html: the storage paragraph now describes the new session cookie instead of the removed session-storage key; last-updated date November 11, 2026.
- Changed files: showcase.js, showcase.css, aboutus.html, privacy.html, support-modal.js (new), crypto-statement/modal.js (removed), CHANGELOG.md. Website-only; Electron port: NO.
- Verification (local Playwright): opens once, closes all four ways, does not reopen after reload or on the other page, keyboard trap and visible focus on every control, fits 320x568, 375x667, 667x375, 768x1024 and desktop with scrolling inside the dialog; game Details dialog unaffected.

## 2026-11-05 - Add NARBE Build n Bash

- Add the new cause-and-effect game to the visible cards (first, marked NEW GAME) and the Details/search data, category Cause & Effect. The collection now contains 35 games.
- The card and Details image use the canonical Hub picture, narbehouse.github.io/bennyshub/images/games/narbebuildnbash.png (stamp ?v=344ee74e0df0, the first 12 hex of its SHA-256); no local thumbnail copy.
- Changed files: index.html and CHANGELOG.md. Website-only listing update; Electron port: NO. Publication requested by the owner.
- Verification: all 35 entries keep matching static cards and Details data, and the count reads 35. The launch URL matches the Hub catalog path. Browser checks (Details dialog, search, launch from the card) are pending: the game page and picture go live only once the NARBE House site is published.

## 2026-10-25 - Add Loops and Switch Songs

- Add both music games to the visible cards and Details/search data, using their real gameplay screenshots from Benny’s Hub. The collection now contains 34 games.
- Keep game images hosted only at narbehouse.github.io/bennyshub/images/games; no local thumbnail copies.
- Changed files: index.html and CHANGELOG.md. Website-only listing update; Electron port: NO. Publication authorized by the owner.
- Verification: all 34 entries retain matching static cards and Details data. Both new Details images decode from the canonical Hub URLs, search finds Loops, and both launch URLs match the Hub catalog. The NARBE House home-page cards also launch the new games. No browser exceptions or console errors. Gameplay thumbnails and the home-page cards were visually reviewed.

## 2026-10-19 - Use Benny’s Hub as the game-image source

- All 30 game-card and Details thumbnails use the canonical URLs from Benny’s Hub’s game catalog; the hero poster shares the Hub Racer image too.
- Removed all 28 redundant files from images/games and the now-empty directory. No game-image copies remain in this website; site branding and switch-kit photography stay local.
- README.md records the Hub as the source of truth for thumbnails and launch paths.
- Changed files: index.html, README.md, CHANGELOG.md and the 28 removed images/games/*.png files. Backup: ../tmp/bug-blaster-pc-20261019/before/switchedgames-canonical-images. Website publication authorized by the owner’s subsequent “push it” instruction; no game-runtime or Electron changes from this cleanup.
- Verification: all 30 card sources match the Hub catalog and all 30 Details images decode with matching launch links in the local candidate preview. The hero uses the Hub Racer image, no local game-image references or folder remain, and no browser exceptions occur. The Bug Blaster card and Details screenshots were visually reviewed. All 33 NARBE House game/tool cards already match Hub launch and thumbnail paths.

## 2026-10-19 - Use the shared Mini Golf thumbnail

- Point the Mini Golf card and Details dialog to the canonical Benny’s Hub thumbnail at https://narbehouse.github.io/bennyshub/images/games/narbeminigolf.png. Future replacements of that image now carry through to SwitchedGames.
- Remove the unused local Mini Golf image and describe the three themed 18-hole courses (54 holes).
- Files: index.html, images/games/narbeminigolf.png (removed), and CHANGELOG.md. Web-only catalog correction; no Electron port required. The PC Hub already has the matching offline thumbnail.
- Verification: card and Details popup render the canonical 1366 × 768 image with no browser errors; all 30 game entries, links and feature flags are preserved.

## 2026-10-17 - Sphere Splash is a new concept

- Mark Sphere Splash as a new concept, as clarified by the owner. Its card shows NEW CONCEPT, the New concepts filter includes it, and Details uses the same classification.
- Files: index.html and CHANGELOG.md. Validation: all 30 games are preserved; the concept filter data now contains Sphere Splash, Ballista and Fish Mystery.

## 2026-10-17 - Sphere Splash and approved game publication

- Publish Sphere Splash and the pending Chasing Rainbows listing after the updated games are available in Benny's Hub. This approval supersedes the local-only status below.
- Add Sphere Splash with a new 1920 x 1080 gameplay screenshot and credit to Bryan R. (Ben's other big brother), working in collaboration with NARBE LLC. The catalog contains 30 games, including 10 Sports and 9 Strategy & Board games.
- Keep the README focused on the catalog. Detailed game documentation, licensing and credits stay in the hosted game folders; card and Details credits remain available.
- Files: index.html, images/games/bennyspheresplash-20261017.png, README.md and CHANGELOG.md.
- Validation: 19 combined browser checks pass for listings, screenshot loading, credits, launch links, favorites, category filters, mobile layout and NARBE House launch buttons. No missing local listing assets or SwitchedGames JavaScript errors.

## 2026-10-17 — Chasing Rainbows (LOCAL ONLY)

- Add Chasing Rainbows to the catalog with its canonical Benny’s Hub game link, existing hosted thumbnail, four-mode description, Strategy & Board category and local multiplayer flag. Catalog: 29 games; Strategy & Board: 8.
- Use Inclusive Imagination®’s exact requested game, artwork, copyright and NARBE House adaptation credits, home URL and social handle in the Details dialog and README.
- Files: index.html, README.md and CHANGELOG.md. The signed form and private rights records are excluded. No game assets are copied into this repository.
- Validation: headless catalog checks pass for all 29 cards, search, multiplayer filtering, required credits, creator and game links, and favorites. No real-browser visual check was run.
- Prepared locally only; the owner will publish from the website workspace after the updated game is ready.


## 2026-10-13 — Updated SwitchedGames branding (WEB-ONLY)

- Use the owner-supplied switchedgames-logo.svg and .png throughout the headers, footers, favicons, social preview, and game-art fallback. Add the missing favicon to Our Story.
- Match the opening animation to the 1000×632 artwork: touching halves, larger centered circles, updated colors and button-swap distances. Hide the recessed seats after landing and match the final flight to the new header proportions.
- Files: index.html, aboutus.html, privacy.html, terms.html, crypto-statement/index.html, showcase.css, showcase.js, the supplied images/branding/switchedgames-logo.* replacements, and CHANGELOG.md.
- Validation: browser checks cover first visit, replay, the assembled mark and header docking at 1366×900, 390×844, and 844×390, reduced motion, all five page favicons, social image and game-art fallback. No local asset failures or page errors. Screenshots and verification notes: ../tmp/switchedgames-logo-20261013/.
- Related logo references and legacy SVG copies are updated in NARBE House and NARBE Foundation. The owner approved publishing this reviewed logo refresh on 2026-10-13.

## 2026-10-13 — Add Pet Pals and Magic Button (WEB-ONLY)

- Owner approved publication after local preparation and review. Publish the NARBE House game files before these listings.
- Add NARBE Pet Pals and NARBE Magic Button as the first two New Game cards, using their existing artwork and canonical Benny's Hub URLs. The catalog now contains 28 games.
- Add Simulation for Pet Pals and include Magic Button in Cause & Effect (four games). Preserve existing multiplayer, editor and new-concept flags.
- Files: index.html, showcase.js, images/games/narbepetpals.png, images/games/narbemagicbutton.png and CHANGELOG.md. No Electron changes.
- Validation: the combined import passes 38 browser checks, including game play, saving, mobile layouts, catalog search/filters/details/images and NARBE House iframe launch buttons. All 257 NARBE House release tests, the build, audit and 1,078 link checks pass.

## 2026-10-12 — Correct multiplayer and editor filters (WEB-ONLY)

- Audit feature flags for all 26 games against the currently published game sources (NARBE House commit 1a8433ca420ef20c704967d1ffa96239d3337819), including real menu actions and editor entry points.
- Add Matchy Match, Connect Four, Battle Boats, and Dice to Multiplayer. The filter now includes 10 games and includes local competitive, cooperative, and shared-screen play.
- Add Word Jumble, Elouise’s Word Search, and Show n Sound to Game editor, bringing it to 8 games with user-facing editors. Per the owner’s clarification, Fish Mystery remains in the collection but its internal story/chart tool is excluded from this filter. Planned editors and name/settings editing do not count.
- Only catalog flags change; all game descriptions, launch URLs, credits, game runtimes, and filter behavior remain unchanged. Files: index.html and CHANGELOG.md. No Electron port.
- Validation: check both full result sets against the audited lists, their two-game intersection, combined genre/search filters, and catalog field preservation; verify the published catalog after release.

## 2026-10-12 — Showcase publication approved (WEB-ONLY)

- The owner approved publishing the reviewed showcase redesign, including the refined logo intro, family story layout, public partnership links, and supporting-page styling. This supersedes the local-review restrictions on the entries below.
- Publish through the existing GitHub Pages main-branch workflow at https://switchedgames.org/. Preserve the previous site at commit 6839365a5ae17103a3673a7202594b68825215bb under the pre-showcase-2026-10-12 tag, in addition to the verified ZIP backup.
- Existing validation covers 26 preserved game URLs, filtering/favorites/details, responsive docking geometry and intro lifecycle, supporting-page content/links, and local HTTP responses. No game-runtime, Foundation-site, or Benny’s Hub changes are included in this publication.

## 2026-10-12 — Supporting pages match the showcase (LOCAL REVIEW)

- Restyle Privacy Policy, Terms of Use, and the official cryptocurrency statement with the shared showcase header, dark palette, orange/blue accents, compact policy navigation, readable content widths, and matching footers. Add a sticky desktop contents menu with a stacked mobile layout and retain print styling.
- Update the SwitchedGames statement dialog colors, typography, backdrop, and button styling; preserve its content, session dismissal, focus handling, and other behavior.
- Preserve all policy/statement wording and dates. Privacy and Terms continue to use device fonts and load no scripts or external font services.
- Validation: original section text, headings and dates compared exactly; local links/anchors/assets, CSS parsing and dialog JavaScript syntax verified. Preview endpoints checked. No browser was available for visual QA.
- Files: privacy.html, terms.html, legal.css, crypto-statement/index.html, crypto-statement/modal.js, CHANGELOG.md. Local preview only; original/published site is unchanged.

## 2026-10-12 — Visible logo docking and family story layout (LOCAL REVIEW)

- Separate the logo’s final flight from the assembly animation. Keep it opaque through an 800ms movement to the header, measure the destination at takeoff, and remove the overlay only after the flight completes. Match the visible SVG bounds and preserve replay, audio, reduced-motion behavior, and original notice startup.
- Show the complete family photo inside its frame on aboutus.html, replacing the cropped cover layout with contain sizing. Reduce the gap between the partnership note and the opening family paragraph to 20–24px.
- Validation: JavaScript syntax, 20 existing DOM checks, and a docking regression check covering fresh responsive geometry, actual animation completion, replay, and delayed startup. Visual browser QA remains unavailable; changes are local to the preview.

## 2026-10-12 — Larger, more dramatic logo intro (LOCAL REVIEW)

- Increase the assembled emblem from 180px to a responsive maximum of 420px. Its size also adapts to short and narrow screens.
- Extend the sequence to 3 seconds: accelerating entrance, impact/rebound, flush buttons that lift out of recessed seats and swap with staggered coin flips on overhead arcs, a settled hold, then docking at the actual header logo.
- Synchronize the mechanical clicks with the collision and each button landing. Preserve replay, silent autoplay fallback, and reduced-motion behavior.
- Change the lead headline to “Fun games. More ways to play.” and link prominent partnership calls to action on the home and story pages directly to the verified, now-public collaboration form.
- Files: showcase.css, showcase.js, index.html and aboutus.html. The original/published site is unchanged.
- Validation: JavaScript syntax, 20 DOM integration checks, intro lifecycle/hold/replay checks, and live local preview asset responses. Visual browser QA was unavailable in this session.


## 2026-10-12 — Game showcase preview (WEB-ONLY, LOCAL REVIEW)

- Preserve the live-site baseline at commit 6839365 on main. Work is isolated on showcase-redesign in ../tmp/switchedgames-showcase; no redesign changes are pushed.
- Backup: F:/PROJECT FILES/WEBSITES/Website Backups/SwitchedGames-before-showcase-2026-10-12/switchedgames-6839365.zip.
- Replace the homepage layout with a compact gameplay-video carousel, arcade sidebar, category/search filters, verified multiplayer/editor filters, new-concept toggle, sorting, browser-local favorites/history, and game detail dialogs. All 26 launch URLs, descriptions, concept notes, and collaborator credits are preserved.
- Add a short two-part emblem introduction, swapping colored centers, mechanical click audio when allowed, replay with sound, reduced-motion fallback, and a transition toward the header mark.
- Retain all switch, audience, kit, collaboration, donation, partner, official-statement, and legal content. Existing support sections are expandable. The official statement retains its session behavior after the intro. Givebutter loads on expanding its section.
- Restyle aboutus.html and retain its full family story and Foundation/LLC distinction. Update privacy.html to describe new browser-local data and deferred donation-widget loading.
- Files: index.html, aboutus.html, privacy.html, showcase.css, showcase.js, story.css, images/branding/family.png, images/games/*, and this changelog. No game-runtime or Electron changes.
- Validation: 20 DOM integration checks passed, plus intro lifecycle/audio-fallback checks, JavaScript syntax checks, local asset and content-preservation checks, and HTTP 200/206 preview/video checks. Visual browser QA was unavailable in this session.


## 2026-10-10 — Publication approved (WEB-ONLY)

- After reviewing the draft and its limitations, the owner instructed "ok push". This supersedes the initial local-only restriction below.
- Publish the current generic notices with the confirmed NARBE LLC operator and narbehousellc@gmail.com request address. Provider/form settings and legal applicability remain follow-up items; no tracking or game behavior changes.

## 2026-10-10 — Privacy, terms and footer links (WEB-ONLY)

- Add privacy.html, terms.html and legal.css: accessible standalone legal pages with separate SwitchedGames scope and no embedded third-party services.
- Add Privacy Policy and Terms of Use links to index.html, aboutus.html and crypto-statement/index.html, retaining existing footer destinations.
- Analytics, donation loading, notice behavior and game links remain unchanged. Align publisher metadata with the owner-confirmed NARBE LLC operator; retain the Foundation support/program distinction.
- Use owner-confirmed narbehousellc@gmail.com for privacy/deletion requests; keep unverified form details generic.
- Local review only; no push or deployment. Factual, consent, contributor-permission and legal review is required before publication.
- Dated, hash-verified originals, research and validation: F:/PROJECT FILES/WEBSITES/Website Backups/SwitchedGames-legal-2026-10-10-1791679705308.
- This CHANGELOG.md records all seven changed/added SwitchedGames files. No Electron port.
