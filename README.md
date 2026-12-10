# Pingle

[![Pipeline](https://github.com/chrispivonka/pingle/actions/workflows/pipeline.yml/badge.svg?branch=main)](https://github.com/chrispivonka/pingle/actions/workflows/pipeline.yml)
[![Release](https://img.shields.io/github/v/release/chrispivonka/pingle?sort=semver)](https://github.com/chrispivonka/pingle/releases/latest)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fchrispivonka.github.io%2Fpingle%2F&label=github.io)](https://chrispivonka.github.io/pingle/)
[![Last commit](https://img.shields.io/github/last-commit/chrispivonka/pingle/main)](https://github.com/chrispivonka/pingle/commits/main)
[![Open PRs](https://img.shields.io/github/issues-pr/chrispivonka/pingle)](https://github.com/chrispivonka/pingle/pulls)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

[![Plain HTML, CSS and JS](https://img.shields.io/badge/stack-HTML%20%2B%20CSS%20%2B%20JS-e34f26?logo=html5&logoColor=white)](index.html)
[![No backend](https://img.shields.io/badge/backend-none-brightgreen)](index.html)
[![GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-222222?logo=githubpages)](https://chrispivonka.github.io/pingle/)
[![Dependabot](https://img.shields.io/badge/dependabot-enabled-025e8c?logo=dependabot)](.github/dependabot.yml)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)

A daily geography game played with the speed of light.

A server is hiding somewhere on Earth. You start with ping times from two probe cities. Tap a city on the map to ping the server from there: the reply time tells you how far away the server could be, and a glowing band of dots shows every place that fits. Overlapping bands narrow it down. Ping from the server's own city to win. You get six pings.

| Site | What it is | Access |
| --- | --- | --- |
| [chrispivonka.github.io/pingle](https://chrispivonka.github.io/pingle/) | The game (`#daily`, `#hard`, `#practice`) | Everyone |

## Contents

- [How the clues work](#how-the-clues-work)
- [Modes](#modes)
- [Features](#features)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Getting started](#getting-started)
- [CI/CD and releases](#cicd-and-releases)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## How the clues work

Light in fiber-optic cable travels about 200 km per millisecond, and a ping goes there and back. So a 40 ms reply puts the server at most about 4,000 km away. Real cables don't follow straight lines, so the true distance is usually about 60–80% of that limit. That window is the band drawn on the map.

## Modes

- **Daily:** the server hides in one of 66 big internet hubs. Everyone gets the same server each day (UTC).
- **Hard:** the server hides in one of about 95 smaller cities, and you can ping from all 161 cities. It's also daily and shared.
- **Practice:** a random server every round. It doesn't count toward your stats.

Pick a mode with the tabs or link to it directly: `#daily`, `#hard`, `#practice`.

## Features

- **Pan and zoom:** drag to pan, pinch or use the +/− buttons to zoom. Ctrl-scroll and trackpad pinch work on desktop. City names appear once you zoom in far enough.
- **Hints:** the side panel counts how many cities still fit every ping, and highlights them in the city list.
- **Stats and streaks:** kept separately for Daily and Hard. They show games played, find rate, current and best streak, and how many pings each win took.
- **Share:** copy an emoji grid of your game.

## Architecture

`index.html` is the whole game: plain HTML, CSS and JavaScript with no build step, no external map data and no backend. Progress and stats stay in your browser's `localStorage`.

- **Ping times are simulated** from the real great-circle distance between cities, with a fixed, per-route detour factor so the same route always gives the same reply.
- **The map** is a dot grid drawn from hand-traced, simplified coastlines included in the source.

## Repository layout

```
index.html   The whole game: page, styles, script, city data and coastlines
LICENSE      MIT
```

## Getting started

Open `index.html` in a browser, or serve the folder with any static server. There's nothing to install or build.

## CI/CD and releases

CI and the site come from the shared [`chrispivonka/github-actions`](https://github.com/chrispivonka/github-actions) pipeline (`.github/workflows/pipeline.yml`), which detects the languages in the repo and runs the matching checks.

| Event | What happens |
| --- | --- |
| Pull request | PR title check, secret and vulnerability scans, workflow lint |
| Merge to `main` | CI, then a release; `feat`, `fix`, `perf`, `refactor`, `revert` or breaking changes also publish the repository root to GitHub Pages |
| Manual run | Republish a release tag (rollback) |

- PR titles must follow [Conventional Commits](https://www.conventionalcommits.org); the title decides whether a merge publishes.
- Dependabot opens weekly updates for GitHub Actions, and they merge themselves once the pipeline passes (`merge-when-green.yml`).

## Roadmap

- [x] Streaks and stats across days
- [x] Hard mode: mystery servers outside the big hubs
- [x] Pinch-to-zoom on the map for phones
- [x] Practice mode
- [ ] Replace simulated pings with real measurements from public probe networks such as RIPE Atlas or Globalping (check each network's data-use terms first)

## Contributing

Issues and suggestions are welcome. Keep pull request titles in Conventional Commit form.

## License

Code is released under the [MIT License](LICENSE).
