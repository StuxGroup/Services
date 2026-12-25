# Changelog

All notable changes to Stux.Group Services (services.stux.group) are documented here. Since
v26.10.23 this project uses [Date Versioning](https://datevers.ing) (`YY.MM.DD`, the UTC release
date, with `-1`, `-2`… for later releases the same day); earlier releases used Semantic Versioning.


## v26.12.25

### Added

- CONTRIBUTING: how to check the site in Safari's engine (WebKit) on Windows, with GNOME Web in Ubuntu (WSL)

## v26.12.22

### Changed

- The StuxAPIs card's tagline is its new motto, "The Code That Connects." (it was "Powering the Stux.Group Ecosystem")

## v26.12.16

### Changed

- Stux.Music is live: its brand card no longer says "Coming soon" and shows live status for stux.music from
  [status.stux.music](https://status.stux.music) (`stux-music:stux-music`), as in the README's brand table

## v26.12.11-3

### Changed

- The brand cards are in a new order: Stuxedo, Stux.Dev, Stux.Games, Stux.Music, StuxAPIs, Stux.Design, Stux.Digital,
  Stux.Cloud (Stux.Games and Stux.Music moved up to third and fourth, StuxAPIs to fifth, Stux.Design to sixth and
  Stux.Cloud to last). The README's brand table
  and the Discord preview's brand list follow it

## v26.12.11-2

### Changed

- The company number (13160574) on the Imprint and in the README links to Stux Group Ltd's entry on Companies House

## v26.12.11-1

### Added

- **A Games group**, with **Purrxel Parade**: Stux.Games' cosy snake-cat puzzle game at
  [parade.purrxel.net](https://parade.purrxel.net). Its card shows live status from
  [status.stux.games](https://status.stux.games), now one of the page's status sources. Game icons live in
  `assets/img/games/`

### Changed

- **Stux.Games is live**: its brand card no longer says "Coming soon", and shows live status from
  status.stux.games instead
- The hero counts 31 services and sites, and its intro mentions games

## v26.12.11

### Added

- **ICO registration.** The Imprint and Privacy Policy say Stux Group Ltd is registered with the UK Information
  Commissioner's Office as a data controller (registration number ZC302579, linked to its entry on ico.org.uk), and
  the Privacy Policy explains how to complain to the ICO. Both are effective 11 December 2026

## v26.11.15-1

### Changed

- **Three-branch flow: `test` → `staging` → `main`.** Work and releases stay on `test`; `staging` only changes
  through a pull request from `test`, and `main` (live) only through one from `staging`. `commit.sh` /
  `commit.bat` refuse to run on `staging` or `main`, and print the push command and both `gh pr create` commands.
  CI also runs on `staging` pushes and on pull requests into `staging`; deploys still come only from `main`.
  CONTRIBUTING's "Branches and going live" and the README describe it

## v26.11.15

### Added

- `dev-server.sh`/`.bat` (and `dev-server.js`) accept `--lan`: the dev server listens on `0.0.0.0` so phones and other
  devices on the local network can open it, and prints the addresses to open (one per IPv4 address, minus
  loopback). Without it, the server stays on `127.0.0.1` only

## v26.11.13-1

### Fixed

- The registered office ends "England, United Kingdom": 124 City Road, London, EC1V 2NX, England,
  United Kingdom

## v26.11.13

### Changed

- The Imprint and README show Stux Group Ltd's new registered office, 124 City Road, London, EC1V 2NX,
  England; the Imprint's effective date is 13 November 2026

## v26.11.08

### Changed

- The status band and Stux.Group Status card say "checked regularly" instead of "checked every 5 minutes":
  GitHub runs the status checks' 5-minute schedule best-effort, often less often, and each status page now
  shows the real check rhythm

## v26.11.07-1

### Added

- A FlashView card (StuxAPIs) after SecretGen, with its icon and live status (`stuxapis:flashview`), and a README row

### Changed

- The hero and the Discord preview count 30 services and sites

## v26.11.07

### Fixed

- The Stuxedo card's live status badge now reads Stuxedo Status (status.stuxedo.com) instead of the Stux.Group
  Status page, through a new `stuxedo` source

## v26.11.06-6

### Changed

- The live status eyebrow shows only the status once it loads ("All operational", "Degraded", "Partial outage" or
  "Major outage"), without the "Stux.Group ·" in front. If the status can't be read, it stays the plain
  "Stux.Group" eyebrow

## v26.11.06-5

### Changed

- **The hero's "Stux.Group" eyebrow is a live status badge.** Same size and pill as before, it now links to
  status.stux.group and, once that answers, shows its overall status (All operational, Degraded, Partial outage or
  Major outage) in the status badge colours, with a dot that pulses when everything's up (still with reduced
  motion). If the status can't be read it stays a plain eyebrow. `CONTRIBUTING.md` documents it

## v26.11.06-4

### Added

- A **Branches** section in `CONTRIBUTING.md`: work on `test`, reach `main` only through a pull request that needs CI to pass and is merged by Leo, with release commits and tags made on `test`

### Changed

- `README.md`'s Versioning section says releases are tagged on `test` and go live when the pull request into `main` is merged

## v26.11.06-3

### Changed

- The release steps in `README.md` and `CONTRIBUTING.md` describe the branch flow: work and release tags on `test`,
  reaching `main` (and the live site) through a pull request. `commit.sh` and `commit.bat` suggest pushing to `test`
- CI also runs on pushes to `test`
- `README.md` lists the brand status pages each brand card links

## v26.11.06-2

### Changed

- The Stuxedo card's Status link goes to status.stuxedo.com, Stuxedo's status landing page (which leads to both
  Stuxedo Web Status and Stuxedo Server Status), instead of straight to status.stuxedo.net.

## v26.11.06-1

### Added

- **Every brand card links its status page**, as Ream.st's already did: Stuxedo (status.stuxedo.net), Stux.Dev,
  Stux.Cloud (the new status.stux.cloud), StuxAPIs, Stux.Music, Stux.Digital, Stux.Design and Stux.Games.

### Changed

- The Stux.Cloud card's live status comes from Stux.Cloud Status (new `stux-cloud` source), now that Stux.Cloud has
  a status page of its own.

## v26.11.06

### Added

- `scripts/badge-icons.py` builds badge-style icons for services without a logo of their own: the brand's mark on a
  round avatar, with a badge in the corner saying what the service is.

### Changed

- **Every card uses its full name, with its own icon.** "Status" is now Stux.Group Status, with a heartbeat badge
  on the Stux.Group mark; the templates are Stux.Group Soonpage, Maintenancepage, Servicepage and GitHub Pages
  Redirect, each with its own badge instead of the shared Stux.Group icon. GithubStats and Lunar Calendar get their
  own badges on the StuxAPIs mark. The icons' alt text uses the same full names.

### Removed

- `assets/img/services/status.svg`, replaced by the Stux.Group Status badge icon.

## v26.10.31-1

### Fixed

- The changelogs page's link preview names the latest release (its `<head>` is rebuilt by `scripts/build-head.js`,
  which v26.10.31 missed).

## v26.10.31

### Fixed

- **The Stux.Group logo in the footer is easy to see in both themes.** Greyed out, the red logo became a dark grey:
  almost invisible on the dark theme and washed out on the light one. It's now lightened on dark backgrounds and
  darkened on light ones (`--logo-base`), at 85% opacity, and still turns red on hover.

## v26.10.23-1

### Changed

- **Stux.Group is live:** its card no longer says "Coming soon" and shows Stux.Group's live status from the Status page instead, like the other live services

## v26.10.23

### Added

- Discord link previews: every page (except the 404 page and the old `/changelog/` redirect) carries a Discord component embed, a richer preview than the plain link card. The homepage shows the service count and every brand as a link, the Boring Legal Stuff hub links each legal page, the changelogs page shows the latest version, and every other page its name and description, each with a couple of link buttons. Open Graph tags are added alongside as the fallback for Discord and other apps
- A full icon set: `favicon.ico` (16, 32 and 48px) and `apple-touch-icon.png` at the site root, and a `site.webmanifest` with 192px, 512px and maskable icons for Android home screens, listed identically on every page, 404 included
- `scripts/build-head.js`, which writes the icon tags, Open Graph tags and Discord previews into every page's `<head>` (`--check` reports any page that's out of date), and a test suite (`bash tests/run.sh`) that CI runs on every push

### Changed

- Stux.Group Services switched from Semantic Versioning (the last semver release was v1.13.1) to [Date Versioning](https://datevers.ing): each release is numbered by its UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. `commit.sh` and `commit.bat` refuse a version that isn't a valid Date Version or is dated in the future, and warn when it's dated before today
- The favicon is served from this site (the Stux.Group icon) instead of the light and dark icons on the brand's media host, so it no longer switches with the browser theme, but browsers that ask for `/favicon.ico` and phones saving the site to the home screen now find one

## v1.13.1

### Changed

- Sm.lol's card uses its new tagline, "The internet, but smol", matching the rebranded sm.lol homepage

## v1.13.0

### Added

- A light/dark toggle at the end of the header on every page, like the brand pages': it shows the theme it switches to (a sun on dark, a moon on light). Until it's used the site follows the system theme; after that the choice is remembered in this browser

## v1.12.3

### Changed

- The hero's count of services and sites is up to date (29): it counts every card except Discontinued, and hadn't been updated as brands and services were added

### Removed

- Stuxedo's Instancepage template: it's Stuxedo's own customer-server page, not a Stux.Group template, so it's no longer listed under Templates (or in the README)

## v1.12.2

### Changed

- The favicon follows the browser's light or dark theme: the deep icon (`icon-dark.png`) on light and the bright one (`icon-light.png`) on dark, straight from the brand's media host instead of a local copy, so a brand colour change is just a new file there
- The logos and icons in the Markdown docs (README and the like) follow GitHub's light or dark theme, using each brand's `logo-light`/`logo-dark` and `icon-light`/`icon-dark` files

## v1.12.1

### Changed

- Our brands is in the same order as the Stux.Group website: Stuxedo, Stux.Dev, Stux.Cloud, StuxAPIs, Stux.Music, Stux.Digital, Stux.Design, Stux.Games (in the README's table too)

## v1.12.0

### Added

- Stux.Digital, Stux.Design and Stux.Games under Our brands (all three coming soon), so all eight Stux.Group brands are listed

### Changed

- "Companies" is now "brands" throughout: the Our brands section, the hero ("The brands, services, APIs and templates…"), its count (8 brands) and the page description. The group's own name, the Stux.Group Brand of Companies, is unchanged
- The brand cards (and Stuxs.Tools and Downl.one) show their icons straight from each brand's media host, the bright mark on dark and the deep one on light (`icon-light.png` / `icon-dark.png`), so a brand's new colours show up here without a site change

## v1.11.0

### Added

- A light theme, following the system preference: warm white backgrounds, dark text and a deeper Stux.Group red (`#b00c0c`) for links, with status badges recoloured to stay readable

### Changed

- Every colour in `style.css` is now a variable on `:root` (header, ghost buttons, accent tints, status badges, footer logo), so the dark theme looks the same and the light theme only redefines them
- The dev-mode site banner follows the page theme instead of always using its dark style
- Changelog section badges use their light-theme colours when the system is in light mode

## v1.10.3

### Added

- A GithubStats card in APIs & libraries, with a live badge from StuxAPIs Status (`stuxapis:githubstats`)

## v1.10.2

### Removed

- The `.project-icon.on-tile` style, so icons can't be put in the bordered tile again

## v1.10.1

### Fixed

- Stux.Dev is marked Coming soon (`data-state="soon"`)
- The StuxAPIs card's Website link goes to stuxapis.net again, not services.stuxapis.net

## v1.10.0

### Added

- A `ream-st` status source (status.ream.st, Ream.st's new status page), and a Status link on the Ream.st card

### Changed

- Ream.st moved from Our companies to Services & tools, since it is a Stux.Group service, not a brand
- Ream.st, Multi.st Twitch and Multi.st YouTube now read their live badge from status.ream.st, as they have moved off Stux.Group Status
- The Artists section is now "Artists & Smart Links"

### Fixed

- Sm.lol's and Lunar Calendar's icons no longer sit in the bordered tile

## v1.9.0

### Added

- A Sm.lol card in Services & tools, with a live badge from Stux.Dev Status (`stux-dev:sm-lol`)
- README: the services list is now split into the site's sections, with each card's badge, plus a Badges section documenting the status sources and `<source>:*`

### Changed

- Lunar Calendar is marked Coming soon, matching services.stuxapis.net
- README: StuxAPIs' site is now services.stuxapis.net, and the Artists section points to artists.stux.music

## v1.8.3

### Fixed

- Stux.Cloud and StuxAPIs are marked Coming soon (`data-state="soon"`), which takes precedence over a live badge

## v1.8.1

### Fixed

- The Status card now has a live badge, showing status.stux.group's overall status (`data-monitor="<source>:*"`)

## v1.8.0

### Added

- An "Artists" section holding the Stux Sharp and Sharp.Stux.Music cards, moved out of Services & tools
- Live badges on the Stux Sharp and Sharp.Stux.Music cards, read from the new Stux.Music Status page (new `stux-music` source, status.stux.music)
- A live badge on the Stux.Cloud card, read from the new Stux.Cloud monitor on Stux.Group Status

## v1.7.1

### Changed

- SeasonalOverlaysLibrary, Kittens and SecretGen now read their live badge from the new StuxAPIs Status page (new `stuxapis` source), now that the StuxAPIs group has moved off Stux.Group Status
- The StuxAPIs company card's website link now goes to services.stuxapis.net, StuxAPIs' own services page

## v1.7.0

### Added

- Live status badges on far more cards: `data-monitor="<source>:<slug>"` reads another status page's `summary.json` (sources `stux-group` (default), `stux-dev`, `stuxiedev`, `robostux`), so Stuxs.Tools, Downl.one and AutoScroll show their live badge from Stux.Dev Status, and SeasonalOverlaysLibrary, Kittens and SecretGen from the new StuxAPIs group on Stux.Group Status
- `scripts/check-repo-links.sh`, which lists linked GitHub repositories that are not public, and a matching rule in `CONTRIBUTING.md`

### Changed

- Cards still keep one badge each, with the same precedence as before (declared state first, then the live status)

### Fixed

- SeasonalOverlaysLibrary no longer overflows its card: the title wraps at Seasonal / Overlays / Library
- The template names are "Maintenancepage" and "Instancepage" (one word, like Soonpage and Servicepage) in the cards, alt text and README

### Removed

- The "Repository" link from cards whose repository is private: Multi.st Twitch, Multi.st YouTube, Stuxs.Tools, Downl.one, Stux Sharp and Sharp.Stux.Music (and the matching README table entries)

## v1.6.0

### Added
- The status section's dot pulses with the same expanding, fading ring as the Online badge dot, coloured by state (green up, amber degraded or partial, red down). It stays still when reduced motion is requested

### Fixed
- Coming soon and Maintenance badges showed two icons (two rockets, two wrenches) because the glyph artwork held a pair; each now shows a single rocket or wrench. Every badge now has exactly one icon: the glyph, the status dot, or none
- The Discontinued badge picked up its grey colours (the HTML class `discontinued` had no style)

## v1.5.0

### Changed
- The hero's seasonal overlay button now asks a question: its label (derived from today's overlay, e.g. "Pumpkins") ends in "?" and switches to "!" while the overlay is playing, then goes back to "?" when it ends. The label change also applies when reduced motion is requested

## v1.4.1

### Fixed
- Kittens and SecretGen show their own icons (the orange cat and the blue padlock) instead of the generic StuxAPIs logo
- SeasonalOverlaysLibrary has a new icon in the library's own purple: a snowflake on stacked overlay layers, replacing the old orange tile

## v1.4.0

### Added

- A Maintenance badge (the site banner's wrench icon and orange) and a Coming soon badge with the banner's rocket icon in purple, declared with `data-state` on a card
- Live status badges read Online (with a pulsing green dot, still when reduced motion is requested), Degraded and Offline

### Changed

- Every service card shows exactly one badge, above its description. The first that applies wins: Discontinued, Template, Maintenance, Coming soon, then the live status. Cards with no state and no monitor show none
- Card states are declared with `data-state` instead of separate badge and status spans; `main.js` only fills the live badge when no state applies

## v1.3.1

### Changed

- The copyright line reads Stux.Group instead of Stux Group Ltd

### Fixed

- The footer's Created-with icons are optically sized, so the heart no longer looks bigger than the code and coffee icons

## v1.3.0

### Added

- `/sitemap/`, a page in the site's own layout listing every page with its full URL, and `sitemap.xml` for crawlers, both generated by `scripts/build-sitemap.py` (the page list lives in that script; `<lastmod>` is each page's last git commit date). It covers the home page, `/changelogs/` and the legal pages
- `robots.txt` with a `Sitemap:` line, and a **Sitemap** link in every footer next to Boring Legal Stuff

### Changed

- The Pages workflow publishes `sitemap.xml`, `robots.txt` and `sitemap/`, and CI checks the sitemap files exist

## v1.2.0

### Added

- A **Changelogs** page at `/changelogs/`, rendering this changelog in the site's own layout with colour-coded section badges (Added, Changed, Fixed, Removed, Security, Deprecated, always in that order). `/changelog/` redirects to it
- The footer's version number (read from the published `VERSION.md`, falling back to "Changelogs") links to the changelogs page
- `CHANGELOG.md` and `VERSION.md` are now published with the site

### Removed

- The "A Stux.Group Service" text link and its separator from the footer brand block; the logo, "Created with" line and links stay

## v1.1.0

### Added

- A brand block in the footer of every page, **Stux.Group logo | A Stux.Group Service**, muted until hovered or focused (the logo fades in smoothly, with the same filter functions in every state)
- A **Created with** line in the footer: a heart, code brackets and a coffee mug, by Stux.Group

### Changed

- The dev-mode banner is the shared Stux site banner: a muted strip with a label chip and a faint icon pattern. It stays at the top and pushes the page down by its exact height, and the sticky header sits below it, so nothing is covered, including on phones. In dev mode, `?banner=soon,maintenance,site` previews the other banner styles
- The footer's copyright sign is an icon, with a hidden "©" for screen readers

## v1.0.0

### Added
- Stux.Group Services, a static index of the Stux.Group Brand of Companies at `services.stux.group`, built like StuxieDev Projects and recoloured in Stux.Group red: 25 services and sites in Featured (Stux.Group, Status, GitHup), Our companies, Services & tools, APIs & libraries and Templates, plus Discontinued (Gaymer.Social)
- Live status pills on every card that `status.stux.group` monitors, and a live overall status band, read from `StuxGroup/Status`'s GitHup data
- Seasonal overlays from StuxAPIs' SeasonalOverlaysLibrary: today's calendar preset plays once per visit (never for people who prefer reduced motion), with a hero button to replay it and a "Try a random one" button on the library's card
- The **Boring Legal Stuff** hub at `/legal/` with Privacy Policy, Terms and Ethics, Cookies Policy, Imprint, Disclaimer and Opt-Out Preferences, and a 404 page
- Self-hosted service icons and fonts (Lato and Poppins)
- `dev-server.js` with `dev-server.sh`/`dev-server.bat`, forcing `DEV_MODE` on locally (`--no-dev-mode` to opt out)
- CI checking key files, HTML and local links, workflow YAML and the version/changelog match; a Pages workflow that publishes only the site files; and a release workflow that turns each `vX.Y.Z` tag into a GitHub Release
- `commit.sh`/`commit.bat` release scripts that read `VERSION.md` and tag `vX.Y.Z`
