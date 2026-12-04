# Counterbuild: League of Legends item recommender

Counterbuild is a single-page web app that recommends items and runes for your League of Legends champion. You can base the picks on your matchup or on what you need right now, such as magic resist, anti-heal or tenacity.

It's one self-contained file (`index.html`) written in plain HTML, CSS and JavaScript, with no frameworks and no build step. Open it in any browser, or host it for free with GitHub Pages.

## Features

- **Champion, position and build style:** all 173 champions, each with a default position you can change (Top, Jungle, Mid, Bot or Support). You can mix build styles to build off-meta, for example damage Sona. Off-style items stay within reason for the champion's kit.
- **Runes:** dropdowns for a full rune page. Your page follows the recommended page for your champion, position and build style until you change a rune yourself. The **Recommended** tab shows a page for every champion.
- **Matchup mode:** add your lane opponent and up to 4 more enemies. The app detects threats (magic or physical damage, healing, shields, heavy CC, burst, tanks, auto-attackers, poke), and you can turn each one on or off.
- **"What I need" mode:** pick needs directly, such as magic resist, anti-heal, armor pen or AP damage.
- **Results:** a top pick with a "Why this item?" list, a recommended build (boots + core), alternative options including cheap early anti-heal components, a team-threat breakdown with rune tips, and a full detail list.
- **Themes:** Default (League), K/DA Popstars, K/DA All Out, Heartsteel and True Damage, each with its own background image (in `bg/`) and icon. The browser remembers your last theme and setup.

## How recommendations work

- Each item is hand-tagged with what it counters or provides and the build styles it suits.
- Each champion has hand-made traits: damage type, healing, shields, CC and so on.
- An item's score is the sum of (need weight × item tag), multiplied by how well the item fits your build style. Off-style items only appear when they come from a closely related style and have the right damage stat for it.

## Data

- Champion list, rune names and item stats come from Riot Data Dragon, **patch 16.23.1**, built into the file. A new patch won't update it automatically.
- **OP.GG snapshot (patch 16.23):** for every champion's main role, the most popular core build, boots, situational items and rune page, with their pick and win rates. The app blends these with its matchup logic. It's a one-time snapshot, not live. 20 champions whose OP.GG rune page didn't read correctly fall back to a hand-written page.
- Positions for other roles and the hand-written rune pages come from general game knowledge, not live win-rate stats.
- The traits for the newest champions (Locke, Yunara, Zaahen) are rough guesses based only on their class.

## Files

- `index.html`: the whole app.
- `bg/`: one background image per theme. Keep this folder next to `index.html`.
- `img/`: optional champion, item and rune pictures (see below).

## Pictures (optional)

The app shows champion, item and rune pictures when the image files sit next to it, and hides those spots when they're missing. See `img/README.md` for the folder layout. The files come from Riot's official Data Dragon pack.

## Ideas / to do

- Add champion, item and rune pictures.
- Refresh the data for new patches.
- Add hand-picked rune pages for each champion's secondary positions.

---

Counterbuild isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing League of Legends. League of Legends and Riot Games are trademarks or registered trademarks of Riot Games, Inc.
