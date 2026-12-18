EarthQuiz is a web app that runs in the browser. Almost everything happens on the player's device: the questions are built there, the answers are scored there, and progress is kept there. A small server exists only for the beta test's leagues.

This page is an overview. The file-by-file map is [`structure.md`](https://github.com/wmyoon/EarthQuiz/blob/master/structure.md), and the [README](https://github.com/wmyoon/EarthQuiz/blob/master/README.md) has the details.

## What it's made with

- **React 19, TypeScript and Vite 7.** Screens have addresses after a `#` (`#/classic/world`), so the app runs on any host that serves plain files.
- **three.js** (through react-globe.gl) for the 3D globe; **SVG** for every other map.
- **Plain JSON files** for the places, built ahead of time by scripts.
- **Cloudflare Pages** to host it, with one Pages Function and a D1 database for the beta's server.

## The parts

| Folder | What it holds |
|---|---|
| `src/engine/` | The rules of every game: which places are asked, how answers are checked and scored, XP, levels, streaks, Review and Passport. Pure functions that never touch the page, so all of it is covered by unit tests. |
| `src/screens/` | One file per page or game. |
| `src/surfaces/` | Where a location answer is given: the 3D globe or the flat map, whichever the device can run. |
| `src/store/` | Everything kept on the device: progress, settings, the round in progress. |
| `src/lib/` | Loading the places, geometry (is this pin inside that border?), map projections, UTC days. |
| `src/pages/` | The public pages, such as [/about](https://earthquiz.org/about) and [/europe](https://earthquiz.org/europe): plain HTML made at build time, for people and search engines. The app doesn't load them. |
| `server/`, `functions/` | The beta's server. |
| `scripts/` | The scripts that build the data, the unit tests, and the script that makes the public pages. |
| `public/data/` | The places, as generated JSON. Never edited by hand. |
| `e2e/` | Tests that drive the site in a real browser. |

## A round, step by step

1. The player opens a game, and the router picks its screen.
2. The screen loads the places for World or China from `public/data`.
3. The engine builds the round: which places, and which kind of question for each.
4. For each answer, the engine checks it and scores it, and the screen shows the result.
5. At the end the store saves progress, XP, the streak, Review's cards, the passport and the history, all on the device.

[`structure.md`](https://github.com/wmyoon/EarthQuiz/blob/master/structure.md) has this as a diagram.

## The data

The build scripts take the sources on [Data sources](Data-sources) and make one registry of places for World and one for China. The full-resolution files are large (about 44 MB and 11 MB), so the app loads simplified copies of about 1.9 MB in all.

The simplifying keeps borders shared: each stretch of border between two places is simplified once and used by both, so neighbours never gap or overlap. `npm run build:data` rebuilds everything.

## The Daily without a server

The Daily's questions come from the date alone ([The Daily](The-Daily)), so every device works them out for itself. When a score is posted to a league, the server scores the answers again with the app's own code, so a posted score can't simply be made up.

## The beta's server

One Cloudflare Pages Function answers everything under `/api/`, backed by a D1 database. A device proves who it is with a random key; the server stores only a hash of it. What the server keeps, and for how long, is set out in the [data policy](https://earthquiz.org/#/beta). The README's "Beta API" section describes how it is built.

## Working offline

After the first visit the browser keeps a copy of the app, so the games work without a connection. The design is in [`docs/OFFLINE-PLAN.md`](https://github.com/wmyoon/EarthQuiz/blob/master/docs/OFFLINE-PLAN.md).
