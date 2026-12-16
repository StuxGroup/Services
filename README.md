<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.group/logo-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.group/logo-dark.png"><img src="https://global.media.stux.group/logo-dark.png" height="100" alt="Stux.Group Logo"></picture>
</p>

# Stux.Group Services

### *Every Stux.Group brand, service, API and template, in one place.*

[Stux.Group Services](https://services.stux.group) is a small, static, no-build-step website that
indexes the Stux.Group Brand of Companies and links out to everything, each with its own repository
and, usually, its own site. It's built the same way as
[StuxieDev Projects](https://github.com/StuxieDev/Projects), in Stux.Group red.

- Plain HTML, CSS and JavaScript: no framework, no bundler, no dependencies to install
- **Live status** on each card, read from status.stux.group and the other brands' status pages
  (all powered by [GitHup](https://githup.stux.group)), see [Badges](#badges)
- **Seasonal overlays** from [SeasonalOverlaysLibrary](https://seasonaloverlayslibrary.stuxapis.net)
  (StuxAPIs): today's preset plays once per visit (never with reduced motion), and the hero button
  replays it
- Deployed to [GitHub Pages](https://pages.github.com/) by `.github/workflows/pages.yml`
- No accounts, no ads, no cookies, no tracking scripts

---

## Services listed here

Grouped as on the site. **Badge** is what the card shows: a fixed state from `data-state`, or a
live status from the `data-monitor` shown (`source:slug`, default source `stux-group`).

### Featured

| Service | What it is | Site | Repo | Badge |
|---|---|---|---|---|
| Stux.Group | The parent of the Stux.Group Brand of Companies | [stux.group](https://stux.group) | [StuxGroup](https://github.com/StuxGroup) (org) | Live: `stux-group` |
| Stux.Group Status | Live status and uptime history of Stux.Group's services | [status.stux.group](https://status.stux.group) | [StuxGroup/Status](https://github.com/StuxGroup/Status) | Live: `stux-group:*` (overall) |
| GitHup | Uptime monitoring and status pages, run entirely on GitHub | [githup.stux.group](https://githup.stux.group) | [StuxGroup/GitHup](https://github.com/StuxGroup/GitHup) | Live: `githup` |

### Our brands

| Service | What it is | Site | Repo | Badge |
|---|---|---|---|---|
| Stuxedo | Hosting and cloud services | [stuxedo.com](https://stuxedo.com) | [Stuxedo](https://github.com/Stuxedo) (org) | Coming soon |
| Stux.Dev | Free, ad-free, no-account web tools | [stux.dev](https://stux.dev) | [StuxDev](https://github.com/StuxDev) (org) | Coming soon |
| Stux.Games | Games and the open-source tools behind them | [stux.games](https://stux.games) | [StuxGames](https://github.com/StuxGames) (org) | Live: `stux-games:stux-games` |
| Stux.Music | The record label for the artist Stux Sharp | [stux.music](https://stux.music) | [StuxMusic](https://github.com/StuxMusic) (org) | Live: `stux-music:stux-music` |
| StuxAPIs | APIs and libraries for the Stux.Group ecosystem | [stuxapis.net](https://stuxapis.net) | [StuxAPIs](https://github.com/StuxAPIs) (org) | Coming soon |
| Stux.Design | The design studio behind every Stux.Group brand | [stux.design](https://stux.design) | [StuxDesign](https://github.com/StuxDesign) (org) | Coming soon |
| Stux.Digital | From idea to online: the front door for a new website | [stux.digital](https://stux.digital) | [StuxDigital](https://github.com/StuxDigital) (org) | Coming soon |
| Stux.Cloud | The infrastructure behind Stuxedo | [stux.cloud](https://stux.cloud) | [StuxCloud](https://github.com/StuxCloud) (org) | Coming soon |

Each brand card also links the brand's own status page: [Stuxedo](https://status.stuxedo.com/),
[Stux.Dev](https://status.stux.dev), [Stux.Games](https://status.stux.games),
[Stux.Music](https://status.stux.music), [StuxAPIs](https://status.stuxapis.net),
[Stux.Design](https://status.stux.design), [Stux.Digital](https://status.stux.digital) and
[Stux.Cloud](https://status.stux.cloud).

### Services & tools

| Service | What it is | Site | Repo | Badge |
|---|---|---|---|---|
| Stuxs.Tools | Free browser utilities, one page per tool | [stuxs.tools](https://stuxs.tools) | — (private) | Live: `stux-dev:stuxs-tools` |
| Downl.one | Media downloader | [downl.one](https://downl.one) | — (private) | Live: `stux-dev:downl-one` |
| AutoScroll | Auto-scrolling image gallery for Reddit | [autoscroll.stux.dev](https://autoscroll.stux.dev) | [StuxDev/AutoScroll](https://github.com/StuxDev/AutoScroll) | Live: `stux-dev:autoscroll` |
| Sm.lol | Short links, bio pages, QR codes, vCard and file links | [sm.lol](https://sm.lol) | — (private) | Live: `stux-dev:sm-lol` |
| Ream.st | Free multi-view stream viewers | [ream.st](https://ream.st) | [Ream-st](https://github.com/Ream-st) (org) | Live: `ream-st:ream-st` |
| Multi.st Twitch | Several Twitch streams at once | [twitch.multi.st](https://twitch.multi.st) | — (private) | Live: `ream-st:multi-st-twitch` |
| Multi.st YouTube | Several YouTube streams at once | [youtube.multi.st](https://youtube.multi.st) | — (private) | Live: `ream-st:multi-st-youtube` |

### Games

| Service | What it is | Site | Repo | Badge |
|---|---|---|---|---|
| Purrxel Parade | Stux.Games' cosy snake-cat puzzle game | [parade.purrxel.net](https://parade.purrxel.net) | — (private) | Live: `stux-games:purrxel-flow` |

Game icons are in `assets/img/games/`.

### Artists & Smart Links

| Service | What it is | Site | Repo | Badge |
|---|---|---|---|---|
| Stux Sharp | The artist Stux Sharp's official site | [stuxsharp.com](https://stuxsharp.com) | — (private) | Live: `stux-music:stux-sharp` |
| Sharp.Stux.Music | Smart-link and release portal for Stux Sharp | [sharp.stux.music](https://sharp.stux.music) | — (private) | Live: `stux-music:sharp-stux-music` |

Every Stux.Music artist is also listed on [artists.stux.music](https://artists.stux.music)
([StuxMusic/Artists](https://github.com/StuxMusic/Artists)).

### APIs & libraries

| Service | What it is | Site | Repo | Badge |
|---|---|---|---|---|
| SeasonalOverlaysLibrary | Dependency-free seasonal particle overlays | [seasonaloverlayslibrary.stuxapis.net](https://seasonaloverlayslibrary.stuxapis.net) | [StuxAPIs/SeasonalOverlaysLibrary](https://github.com/StuxAPIs/SeasonalOverlaysLibrary) | Live: `stuxapis:seasonaloverlayslibrary` |
| Kittens | Random kitten images API | [kittens.stuxapis.net](https://kittens.stuxapis.net) | [StuxAPIs/Kittens](https://github.com/StuxAPIs/Kittens) | Live: `stuxapis:kittens` |
| SecretGen | Secret generator API | [secretgen.stuxapis.net](https://secretgen.stuxapis.net) | [StuxAPIs/SecretGen](https://github.com/StuxAPIs/SecretGen) | Live: `stuxapis:secretgen` |
| FlashView | Plays SWF (Flash) files in the browser with a self-hosted Ruffle | [flashview.stuxapis.net](https://flashview.stuxapis.net) | [StuxAPIs/FlashView](https://github.com/StuxAPIs/FlashView) | Live: `stuxapis:flashview` |
| GithubStats | GitHub statistics cards API | [githubstats.stuxapis.net](https://githubstats.stuxapis.net) | [StuxAPIs/GithubStats](https://github.com/StuxAPIs/GithubStats) | Live: `stuxapis:githubstats` |
| Lunar Calendar | Lunar calendar API (fork of hnthap's project) | — | [StuxAPIs/LunarCalendar](https://github.com/StuxAPIs/LunarCalendar) | Coming soon |

### Templates

| Service | What it is | Site | Repo | Badge |
|---|---|---|---|---|
| Stux.Group Soonpage | "Coming soon" page template | [soonpage.stux.group](https://soonpage.stux.group) | [StuxGroup/soonpage](https://github.com/StuxGroup/soonpage) | Template |
| Stux.Group Maintenancepage | Maintenance page template | [maintenancepage.stux.group](https://maintenancepage.stux.group) | [StuxGroup/maintenancepage](https://github.com/StuxGroup/maintenancepage) | Template |
| Stux.Group Servicepage | Placeholder for services not yet set up | [servicepage.stux.group](https://servicepage.stux.group) | [StuxGroup/servicepage](https://github.com/StuxGroup/servicepage) | Template |
| Stux.Group GitHub Pages Redirect | Redirects `username.github.io` to a custom domain | — | [StuxGroup/GitHubPagesRedirect](https://github.com/StuxGroup/GitHubPagesRedirect) | Template |

### Discontinued

| Service | What it is | Site | Repo | Badge |
|---|---|---|---|---|
| Gaymer.Social | LGBTQ+ Mastodon instances (discontinued September 2026) | [gaymer.social](https://gaymer.social) | [GaymerSocial](https://github.com/GaymerSocial) (org) | Discontinued |

These tables (and the matching cards on the site) are the source of truth for what's listed. Update
both together when a service is added, retired or renamed.

### Badges

Each card shows exactly one badge, above its description. A `data-state` wins, in this order of
precedence: Discontinued, Template, Maintenance, Coming soon. Otherwise `main.js` shows a live
Online / Degraded / Offline badge from the card's `data-monitor`, read from that status page's
`data/summary.json`. `<source>:*` shows the page's overall status instead of one monitor's. With no
monitor, or no status available, the card has no badge.

| Source | Status page | Repo |
|---|---|---|
| `stux-group` (default) | [status.stux.group](https://status.stux.group) | [StuxGroup/Status](https://github.com/StuxGroup/Status) |
| `stux-dev` | [status.stux.dev](https://status.stux.dev) | [StuxDev/Status](https://github.com/StuxDev/Status) |
| `stux-cloud` | [status.stux.cloud](https://status.stux.cloud) | [StuxCloud/Status](https://github.com/StuxCloud/Status) |
| `stuxapis` | [status.stuxapis.net](https://status.stuxapis.net) | [StuxAPIs/Status](https://github.com/StuxAPIs/Status) |
| `ream-st` | [status.ream.st](https://status.ream.st) | [Ream-st/Status](https://github.com/Ream-st/Status) |
| `stux-music` | [status.stux.music](https://status.stux.music) | [StuxMusic/Status](https://github.com/StuxMusic/Status) |
| `stux-games` | [status.stux.games](https://status.stux.games) | [StuxGames/Status](https://github.com/StuxGames/Status) |
| `stuxiedev` | [status.stuxie.dev](https://status.stuxie.dev) | [StuxieDev/Status](https://github.com/StuxieDev/Status) |
| `robostux` | [status.robo.st](https://status.robo.st) | [RoboStux/Status](https://github.com/RoboStux/Status) |

`scripts/check-repo-links.sh` lists any linked repository that isn't public; private repos get no
Repository link.

## Local development

```
./dev-server.sh          # http://127.0.0.1:8080, DEV_MODE forced on
./dev-server.sh 3000 --no-dev-mode
./dev-server.sh --lan    # also open it from a phone on your network (prints the addresses)
```

On Windows, use `dev-server.bat` instead. No `npm install` needed: the dev server is a single
dependency-free Node script (`dev-server.js`); Node just needs to be installed. See
[CONTRIBUTING.md](CONTRIBUTING.md) for more.

Each page's icon tags, Open Graph tags and Discord link preview are generated into its `<head>` by
`node scripts/build-head.js`; run it after changing a page's title or description. Run the tests
with `bash tests/run.sh` (Node's built-in test runner, nothing to install).

## Releasing

1. Update `CHANGELOG.md`
2. Set `VERSION.md` to today's UTC date (see [Versioning](#versioning))
3. Update this README if relevant
4. Run `./commit.sh` (or `commit.bat`): it reads `VERSION.md`, checks it's a valid Date Version,
   commits, and tags it (`v26.10.23`)
5. `git push origin test --tags`; the release workflow then publishes a GitHub Release from the
   matching `CHANGELOG.md` section
6. Open a pull request from `test` into `staging` (`gh pr create --base staging --head test`); once it's merged and checked, open one from `staging` into `main` (`gh pr create --base main --head staging`). The site deploys when that one is merged

Work happens on `test` (or a branch off it), never on `main`. Changes reach `main` only through a pull request from `staging`, and `staging` only through one from `test`; the release commit and tag are made on `test` and go live when the pull request is merged.

## Versioning

Stux.Group Services uses [Date Versioning](https://datevers.ing): each release is numbered by its
UTC release date as `YY.MM.DD` (e.g. `26.10.23`), with `-1`, `-2`… for further releases that day.
See [CHANGELOG.md](CHANGELOG.md) for what changed in each.

Releases are committed and tagged on the `test` branch and go live through pull requests from `test` into `staging`, then from `staging` into `main`; see [Branches and going live](CONTRIBUTING.md#branches-and-going-live).

## License

&copy; 2026 Stux.Group. All rights reserved. This repository is not licensed for reuse or
redistribution. Lato and Poppins (`assets/fonts/`) are under the SIL Open Font License.

---

*Stux.Group is the parent of the <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.group/icon-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.group/icon-dark.png"><img src="https://global.media.stux.group/icon-dark.png" height="14" alt="Stux.Group" valign="middle"></picture> Stux.Group Brand of Companies.*

"Stux.Group" is the trading name of **Stux Group Ltd**, a company registered in England and Wales (company no. [13160574](https://find-and-update.company-information.service.gov.uk/company/13160574)), registered office 124 City Road, London, EC1V 2NX, England, United Kingdom.
