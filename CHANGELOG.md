# Changelog

All notable changes to Stux.Dev Soonpage are documented here.

Each release's sections come in this order: Added, Changed, Fixed, Removed, Security, Deprecated. This project uses [Date Versioning](https://datevers.ing) since v26.10.23 (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used [Semantic Versioning](https://semver.org/).

## v26.12.22

### Changed

- The README's footer is the standard Stux.Dev one, the same in every Stux.Dev repository: built and maintained by Stux.Dev, hosted by Stuxedo, part of the Stux.Group brand of businesses.

## v26.11.15-1

### Changed

- Releases go live through a `staging` branch: `test` → `staging` → `main`, each step a pull request reviewed and merged by Leo. Nothing is pushed to `staging` or `main` directly. `commit.sh` / `commit.bat` now refuse to run on `staging` or `main`, and after tagging they print the push command and both `gh pr create` commands. CONTRIBUTING has a "Branches and going live" section, the README's Versioning section says so, and CI also runs on `staging` (deploys stay on `main`).

## v26.11.15

### Added

- `dev-server.sh`/`.bat` take `--lan`, so the site can be opened from a phone or another device on the local network: it listens on all interfaces (`0.0.0.0`) instead of `127.0.0.1` only, and prints the addresses to open, one per IPv4 address (usually the `192.168.x.x` one). Without it the server stays on `127.0.0.1`. The README and CONTRIBUTING describe it.

## v26.11.13

### Changed

- The Imprint page gives Stux Group Ltd's new registered office, 124 City Road, London, EC1V 2NX, England, United Kingdom, instead of 82a James Carter Road, Mildenhall, England, IP28 7DE. The company number (13160574) and "registered in England and Wales" are unchanged.

## v26.11.06-2

### Added

- A `test` branch. Work happens on `test`, and changes reach `main` only through a pull request from `test`, which needs CI to pass and is reviewed and merged by Leo; release commits and tags are made on `test` and go live when it's merged. CONTRIBUTING has a Branches section, its release steps end by pushing `test` and opening that pull request, and the README's Versioning section says so.

### Changed

- CI also runs on pushes to `test`.

## v26.11.06-1

### Fixed

- CI's HTML check passes again. The validator rejected the colon in the Discord preview's `id="discord:component-embed"`
  (the ID Discord looks for), so `.htmlvalidate.json` now allows relaxed IDs, as Stux.Dev Servicepage's already does.

## v26.11.06

### Changed

- The README and CONTRIBUTING call this template by its full name, Stux.Dev Soonpage, as services.stux.dev does.
- The README's Getting Started uses `./dev-server.sh` instead of opening `index.html` directly, lists the legal pages and
  the changelog page among the features, and its License section gives the copyright holder, Stux.Group.
- CONTRIBUTING no longer calls this a single-file template (it has a home page, the legal pages, a changelog page and a
  404 page), and its pre-commit check uses the dev server.
- This changelog's intro gives the house section order instead of citing Keep a Changelog, whose order differs.

## v26.10.26

### Security

- The CI workflow runs on Node.js 24 instead of the end-of-life Node.js 20, which has no fix for the Brotli decoder vulnerability CVE-2026-111497

## v26.10.23-1

### Added

- A full icon set from the brand's own icon: `favicon.ico` (16, 32 and 48px) and `apple-touch-icon.png` at the site root, and a `site.webmanifest` with 192px, 512px and maskable icons, so the page has a proper icon in browser tabs, bookmarks and on phone home screens (the home-screen icons sit on a white background, as iOS would otherwise fill the icon's transparent corners with black). Every page lists the same icons, served from this site instead of the media host
- Discord link previews: sharing any page in Discord shows a custom preview in the Stux.Dev brand colour, with the page's name, what it is and a few links (Stux.Dev, Services on the coming-soon page; the legal pages link back to Boring Legal Stuff). Names and descriptions show as plain text, and the 404 page has none. They're pre-built into each page by `python scripts/build-discord-embeds.py`, which `scripts/build-sitemap.py` now runs too
- `tests/site.sh`, which checks that every preview is valid JSON under Discord's 3,000-byte limit and none is on the 404 page, that the icon files have the right sizes, and that every page's `<head>` carries the same icon tags. CI runs it

## v26.10.23

### Added

- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v1.1.5
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps

## v1.1.5

### Changed

- The favicon follows the browser's light or dark theme: the deep icon (`icon-dark.png`) on light and the bright one (`icon-light.png`) on dark, straight from the brand's media host, so a brand colour change is just a new file there
- The logos and icons in the Markdown docs (README and the like) follow GitHub's light or dark theme, using each brand's `logo-light`/`logo-dark` and `icon-light`/`icon-dark` files

## v1.1.4

### Changed

- The favicon follows the browser's light or dark theme: the deep icon (`icon-dark.png`) on light and the bright one (`icon-light.png`) on dark, straight from the brand's media host, so a brand colour change is just a new file there
- The logos and icons in the Markdown docs (README and the like) follow GitHub's light or dark theme, using each brand's `logo-light`/`logo-dark` and `icon-light`/`icon-dark` files

## v1.1.3

### Changed

- README footer now matches the Stux.Dev `.github` footer ("Built & Maintained by Stux.Dev…" and "Stux.Dev is a part of the Stux.Group brand of businesses"), like every other Stux.Dev repository

## v1.1.2

### Changed

- The footer's copyright year is worked out automatically: the start year alone in the first year, then START–CURRENT

## v1.1.1

### Changed

- The copyright line reads Stux.Group instead of Stux Group Ltd

### Fixed

- The footer's Created-with icons are optically sized, so the heart no longer looks bigger than the code and coffee icons

## v1.1.0

### Added
- A dev-mode banner, the shared Stux site banner (`assets/site-banner.css` + `assets/site-banner.js`), shown only when the page is opened from localhost (`dev-server.sh`/`.bat`); `?banner=soon,maintenance,site` previews the other banner types locally, and the live site never shows one. It sits above the page without covering it
- The footer brand row on the main page: the Stux.Dev logo, "A Stux.Dev Service" (linking to services.stux.dev), 28px tall and grey until hovered or focused, plus a "Created with love / code / coffee by Stux.Dev" line. This site is on GitHub Pages, so there is no Powered by Stuxedo badge
- `/sitemap` (an HTML page in the site's layout listing every page) and `sitemap.xml`, committed as static files and regenerated with `python scripts/build-sitemap.py` (`lastmod` comes from each page's last git commit); `robots.txt` points at it and the footer links to it

### Changed
- The copyright symbol on the legal pages is a small inline SVG glyph, with a visually hidden "Copyright" so screen readers still read it

## v1.0.4

### Changed
- `changelog.html` now sorts each release's `###` sections into a fixed order — Added, Changed, Fixed, Removed, Security, Deprecated — at render time, rather than trusting the order `CHANGELOG.md` lists them in; unknown section types go last
- Changelog type badges now use the fixed family palette — Added `#2ecc71`, Changed `#3ba7ff`, Fixed `#ffa64d`, Removed `#ff4d4d`, Security `#b06bff`, Deprecated `#8a8a94` — as tinted badges (coloured text on a light tint of the same hue), with darker variants of each for the light theme

## v1.0.3

### Fixed
- The footer's changelog/version link (and other footer links) turned accent-purple once visited — `a:visited` carries a pseudo-class, giving it higher CSS specificity than the plain `footer a` selector meant to keep footer links muted, so it kept winning regardless of source order. Every affected footer link now also styles `footer a:visited` explicitly.

## v1.0.2

### Fixed
- GitHub Pages was using the legacy branch-deploy build system, which can silently stop auto-deploying with no error recorded anywhere (discovered on SeasonalOverlaysLibrary — its live site served stale content for over an hour with no visible failure). Switched to GitHub Actions-based Pages deployment (`.github/workflows/pages.yml`), making every deploy an ordinary, observable CI run instead.

## v1.0.1

### Changed

- Heading now reads "This service and/or website", since this page is also reused when the Stux.Dev website itself is coming soon, not just a service

## v1.0.0

### Added

- Initial release: self-hosted Gontserrat and Creato Display fonts (matching
  Stux.Dev's actual tools, Stuxs.Tools and Downl.one), a "Boring Legal Stuff"
  legal hub (`legal.html` + `legal/`), `changelog.html` that fetches and
  renders `CHANGELOG.md` at runtime, a version indicator fetched live from
  `VERSION.md`, cross-origin `postMessage` title sync, `dev-server.sh` /
  `dev-server.bat`, and a custom `404.html` error page
