# Changelog

## 0.1.0

The game is **Beacon Hunt**, two words like the other games (it was written BeaconHunt before this first release;
togetherings-org/plans#19). Ids, the repository, the pack tool's name (`beacon-pack`) and photo packs don't change.

First version. Needs Edugame Hub 0.3.0 or later (in Kolibri, or on its own). It's a Server Game
(`"type": "server"`): the hub's server keeps the answers, so it's installed on the games page, not put in a
channel.

- **The icon:** its dark square has a lighter edge, so it shows on dark pages, and the picture stays inside the rounded corners (Edugame Kit's docs/ICONS.md).
- The game: a street photo (360° photos can be looked around) and a world map. Two modes: find
  the country (1,000 points, or 500 for a country next door, 300 for the same region, 100 for the
  same continent) or put a pin on the place (up to 1,000 points, fewer the further away).
- Maps: the whole world or one of seven continents. Disputed areas and some territories are left
  out for now.
- How often countries come up: by (area × population)^¼ in country mode, so small countries still
  come up regularly, and by its square in place mode, so big, populous countries come up much more
  often. No country gets more than 5% of the rounds, or much more than its share of the photos.
  Populations are Natural Earth's (`tools/population.json`).
- After each guess: the answer on the map, the points and the photo's credit. 1 to 10 photos a game.
- The pack tool, `beacon-pack`: makes a region's photo pack from Mapillary, spread over the
  region's countries and away from borders, with the photos' credits and license, and each
  photo's region, continent and neighbouring countries for scoring.
- The world map comes from Singe Maps (Natural Earth borders).
- ACCESSIBILITY.md says what Beacon Hunt does so that everyone can play it, and its known gaps. For the website: a `catalogue` section in `game/edugame-hub.json` (a game) with its subtitle.
