# Changelog

## [0.3.4-beta] - 2026-12-21

### Changed
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [0.3.3-beta] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [0.3.2-beta] - 2026-12-18

> **Beta:** client performance update, not tested in game yet. Report anything that behaves differently.

### Changed
- Client performance: the corners of a billboard are cached until the board changes, and boards that are not on screen are not drawn.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`, `.github/workflows/release.yml`
- `client/modules/render.lua`

## [0.3.1] - 2026-12-18

### Fixed
- The Integrations page of the settings shows the alert, context, dispatch, input, skill check and weather modules translated in every language.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `locales/*.json`

## [0.3.0] - 2026-12-18

### Added
- Server side security with its own settings page (Security): session token on every request, rate limit and spam protection, payload checks, unknown trigger detection, permission checks on every admin request. Violations are logged, fire `bxnde-billboard:server:violation` and the `OnSecurityViolation` hook, and kick after a number of them.
- Permissions per action: every action (`config`, `boards`, `images`, `rentals`) has its own rule with ACE permissions, framework groups and jobs (`police` or `police:2`). The old single rule is copied to every action on the first start.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/images.lua`
- `client/modules/nui.lua`
- `client/modules/state.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `server/custom.lua`
- `server/main.lua`
- `server/modules/admin.lua`
- `server/modules/images.lua`
- `server/modules/rentals.lua`
- `server/modules/settings.lua`
- `server/permissions.lua`
- `server/security.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [0.2.4] - 2026-12-18

### Fixed
- The look (layout and accent colour) is now the same in every bxnde script. Saving it in the settings of any bxnde script changes it everywhere, so all windows open with the look you picked.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `client/modules/nui.lua`
- `server/modules/admin.lua`
- `server/modules/settings.lua`
- `web/*`

## [0.2.3] - 2026-12-16

### Added
- Update check: a few seconds after start the server console shows if a newer version is out, with the changes you are missing and the download link. Only the resource name and the running version are sent. `set bxnde_versioncheck 0` turns it off.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `README.md`
- `server/modules/version.lua` (new)

## [0.2.2] - 2026-12-14

### Fixed
- Opening another page in a panel now always starts at the top of the page, so you do not have to scroll back up.
- Long side menus fade out at the bottom when more items are below. The fade goes away when everything fits.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [0.2.1] - 2026-12-14

### Fixed
- The settings panel tutorial no longer opens when it is turned off in bxnde-bridge.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `web/*`

## [0.2.0] - 2026-12-14

### Added
- Step-by-step tutorial in the settings panel: pages, changing a setting, saving and appearance. Task steps only move on when you really did them. Restart it any time with the cap button in the toolbar.
- The tutorial follows the bxnde-bridge setting (every open, only until finished once, or never). Needs bxnde-bridge 0.15.0 for the setting; without it the tutorial shows on every open.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `locales/ar.json`
- `locales/cs.json`
- `locales/de.json`
- `locales/en.json`
- `locales/es.json`
- `locales/fr.json`
- `locales/hu.json`
- `locales/it.json`
- `locales/nl.json`
- `locales/pl.json`
- `locales/pt.json`
- `locales/ro.json`
- `locales/ru.json`
- `locales/sv.json`
- `locales/tr.json`
- `web/*`

## [0.1.3] - 2026-12-12

### Fixed
- The loading spinner is now always in the middle of the content area, on every page and every layout.

### Files
- `fxmanifest.lua`
- `web/*`

## [0.1.2] - 2026-12-12

### Changed
- bxnde colour picker in place of the browser's native one: saturation / brightness area, hue slider, old / new preview, HEX and RGB inputs, palette and last used colours; Escape closes only the picker. Used by the slide colours (background, gradient, text, accent) and the custom accent colour.

### Files
- `fxmanifest.lua`
- `web/*`

## [0.1.1] - 2026-12-12

Requires bxnde-bridge >= 0.11.0.

### Changed
- Slide transitions on placed billboards are slower and smoother (1.4 s, ease in-out) and look the same as the preview of the editor.
- The next slide only starts once its images are loaded, so a transition never shows a half loaded picture.
- The transition picker plays the preview at once when the mouse moves over a tile.
- Soft UI sounds in the panels.

### Fixed
- The outgoing and the incoming slide used different transitions when the transition changed between slides.

### Files
- `README.md`
- `fxmanifest.lua`
- `web/*`

## [0.1.0] - 2026-12-12

Requires bxnde-bridge >= 0.10.0.

### Added
- Billboard creator (`/billboardcreator`): overview, billboard list, editor with live preview, image library, rental moderation.
- Images uploaded from the computer (compressed to WebP, stored in the database) or linked by https URL, with an optional domain whitelist.
- 12 text templates, 8 bundled fonts, colours, gradients, alignment, text size, image fit and darkening per slide.
- Slideshows with up to 12 slides, per-slide duration and 13 transitions (fade, slide in four directions, zoom in / out, flip, rotate, blur, wipe, circle, none), each with a live preview in the editor.
- Freely sizable billboards with tilt and double sided mode; in-game placement with wall snapping and bxnde key hints.
- Per-board view distance, brightness and visibility; teleport and "use my position".
- Player rentals (`/billboardrent`): daily price, approval, refunds (also offline), society income, extension and withdrawal, renter limits.
- Settings panel (`/billboardconfig`): commands, permissions, rendering, uploads, rental, appearance, integrations.
- Server and client exports, events, custom hooks; 15 languages; automatic `bxnde_billboard_*` tables.

### Files
- `CHANGELOG.md` (new)
- `README.md` (new)
- `client/*` (new)
- `fxmanifest.lua` (new)
- `locales/*` (new)
- `server/*` (new)
- `shared/*` (new)
- `types/*` (new)
- `web/*`
