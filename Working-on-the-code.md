This page points to the documents in the repository, which are kept up to date with the code. It doesn't repeat them.

## Running it

```bash
npm install
npm run dev
```

`npm run build` makes the production site in `dist/`, and `npm run preview` serves it.

## Testing it

```bash
npm run lint && npm run typecheck && npm test
```

`npm test` runs the unit tests in under a minute: scoring, the engines, the store, the router and the server. `npm run test:e2e` drives the site in a browser with Playwright; the first run needs `npx playwright install chromium`.

More in the README, under [Tests](https://github.com/wmyoon/EarthQuiz/blob/master/README.md#tests).

## How a change reaches the live site

Every change goes through a pull request into `staging`, is checked there, and reaches earthquiz.org only in a release from `staging` to `master`.

| Step | Where it goes |
|---|---|
| A pull request | Its own private preview site |
| Merged into `staging` | The private staging site |
| A release into `master` | [earthquiz.org](https://earthquiz.org) |

- [How a pull request gets to the live site](https://github.com/wmyoon/EarthQuiz/blob/master/docs/HOW-PRS-GO-LIVE.md): each step, and what the tests do, in plain words.
- [Versioning](https://github.com/wmyoon/EarthQuiz/blob/master/docs/VERSIONING.md): how releases are numbered and recorded.
- [Changelog](https://github.com/wmyoon/EarthQuiz/blob/master/CHANGELOG.md): every release, newest first. They are also under [Releases](https://github.com/wmyoon/EarthQuiz/releases).

## Finding your way

- [`structure.md`](https://github.com/wmyoon/EarthQuiz/blob/master/structure.md): what every folder and main file is for.
- [How it's built](How-it-is-built): the overview in this wiki.
- The [README](https://github.com/wmyoon/EarthQuiz/blob/master/README.md): data builds, scoring rules, deploys and the beta's server.
