<div align="center">

# bxnde-billboard

**Design billboards in game — images or text, 12 templates, slideshows with 13 transitions and player rentals.**

![version](https://img.shields.io/badge/version-0.2.3-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Billboard creator for FiveM: design advertising boards in game and place them anywhere in the world, with images, texts, templates and slideshows. Players can rent billboards for their own adverts. No config file: everything is set in game and stored in the database.

## Features

- **Creator** (`/billboardcreator`): every billboard on one page, editor with live preview
- **Images** from the computer (drag & drop, compressed to WebP in the panel, stored in the database) or from any https URL (optional domain whitelist); shared image library
- **12 templates** for custom text: image only, classic, split, big text, sale, event, hiring, brand, wanted, quote, news (ticker), neon (flicker)
- 8 bundled fonts, colours, gradient background, alignment, text size, image fit and darkening per slide
- **Slideshow**: up to 12 slides per billboard, duration and one of 13 transitions per slide (fade, slide left / right / up / down, zoom in / out, flip, rotate, blur, wipe, circle, none) with live previews in the editor
- **Any size**: width and height in metres (0.5 - 60 m), aspect ratio presets, tilt, double sided boards
- **In-game placement**: aim with the camera, snaps flat onto walls or stands free, mouse wheel resizes, arrows rotate and tilt
- Per-board view distance and brightness, visibility toggle, teleport and "use my position"
- **Rental** (`/billboardrent`): players rent free billboards per day, design their own advert, extend or withdraw; optional admin approval (content changes are reviewed too), refunds (also to offline players), society income, template / upload / URL limits for renters
- Performance: only the nearest billboards are drawn (configurable count, distance and texture resolution), textures are reused
- Settings panel (`/billboardconfig`) with live appearance preview
- 15 languages
- Works with every framework and inventory supported by bxnde-bridge

## Requirements

- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge >= 0.11.0

## Installation

1. Put the `bxnde-billboard` folder in your resources.
2. `server.cfg`:
   ```
   ensure oxmysql
   ensure bxnde-bridge
   ensure bxnde-billboard
   ```
3. In game: `/billboardcreator` → New billboard → content → Place in game → Save.

No SQL import is needed, the `bxnde_billboard_*` tables are created automatically.

## Commands

| Command | Description |
|---|---|
| `/billboardcreator` | Creator: billboards, image library, rentals (name configurable) |
| `/billboardconfig` | Settings panel (name configurable) |
| `/billboardrent` | Rental panel for players (only when renting is enabled, name configurable) |
| `bxnde-billboard:resetperms` | Server console: resets the panel permission |

## Permissions

By default anyone with the `command` ACE can open the creator and the settings; this can be changed on the panel. The `bxnde-billboard.admin` ACE always has access. The rental panel is open to every player.

## Placement controls

| Key | Action |
|---|---|
| Mouse wheel | Size (Shift: width only, Ctrl: height only) |
| Left / Right arrow | Rotate (Shift: faster) |
| Up / Down arrow | Tilt |
| Page Up / Page Down | Distance from the wall (free mode: distance from the camera) |
| G | Wall snapping / free mode |
| E | Place |
| Backspace / Esc | Cancel |

## Database

| Table | Content |
|---|---|
| `bxnde_billboard_settings` | Settings |
| `bxnde_billboard_boards` | Billboards (JSON) |
| `bxnde_billboard_images` | Image library (compressed images and thumbnails) |
| `bxnde_billboard_rentals` | Rentals and their history |
| `bxnde_billboard_refunds` | Refunds waiting for offline players |

## Customisation

`client/custom.lua` and `server/custom.lua` are not escrowed. Returning `false` from a `Can*` hook cancels the action.

```lua
-- server/custom.lua
function Custom.CanRent(src, boardId, days) return true end      -- before a player rents a billboard
function Custom.OnRent(src, boardId, days, price) end            -- after a rental request was paid

-- client/custom.lua
function Custom.ShouldDraw(board) return true end                -- false hides a billboard for this player
```

## Server exports

```lua
exports['bxnde-billboard']:GetBoards()                    -- every billboard (table by id)
exports['bxnde-billboard']:GetBoard(id)                   -- one billboard or nil
exports['bxnde-billboard']:SaveBoard(data)                -- create / update, returns board, err
exports['bxnde-billboard']:DeleteBoard(id)                -- true when deleted
exports['bxnde-billboard']:SetBoardSlides(id, slides)     -- replace the slides (e.g. from a business script)
exports['bxnde-billboard']:SetBoardEnabled(id, enabled)   -- show / hide a billboard
exports['bxnde-billboard']:GetActiveRental(id)            -- running rental of a billboard or nil
exports['bxnde-billboard']:GetRentalsOf(identifier)       -- open rentals of a player
exports['bxnde-billboard']:GetImages()                    -- image library (metadata)
exports['bxnde-billboard']:OpenPanel(source, view)        -- 'creator' | 'config' | 'rent'
exports['bxnde-billboard']:IsAdmin(source)                -- may open the creator
exports['bxnde-billboard']:GetSettings()                  -- current settings
```

A slide looks like this (missing fields get the template defaults):

```lua
{
    template = 'classic',          -- image, classic, split, bigtext, sale, event, hiring, brand, wanted, quote, news, neon
    title = 'Burger Shot', subtitle = 'Open 24/7', text = 'Vespucci Blvd.', badge = '-20%',
    image = 'https://example.com/ad.webp',   -- or 'lib:<image id>'
    logo = '', font = 'anton', color = '#ffffff', accent = '#facc15', bg = '#0f172a', bg2 = '#1e3a8a',
    align = 'left', fit = 'cover', overlay = 35, scale = 100, duration = 8, transition = 'fade',
}
```

## Client exports

```lua
exports['bxnde-billboard']:IsOpen()            -- a window of this resource is open
exports['bxnde-billboard']:Close()             -- closes it
exports['bxnde-billboard']:IsPlacing()         -- placement mode is running
exports['bxnde-billboard']:GetNearestBoard()   -- nearest billboard and its distance
exports['bxnde-billboard']:GetBoards()         -- billboards known by the client
```

## Events

Server (`AddEventHandler`):

```lua
AddEventHandler('bxnde-billboard:server:settingsSaved', function(settings) end)
AddEventHandler('bxnde-billboard:server:boardSaved', function(board) end)
AddEventHandler('bxnde-billboard:server:boardDeleted', function(id) end)
AddEventHandler('bxnde-billboard:server:imageUploaded', function(source, image) end)
AddEventHandler('bxnde-billboard:server:imageDeleted', function(id) end)
AddEventHandler('bxnde-billboard:server:rentalRequested', function(source, rental) end)
AddEventHandler('bxnde-billboard:server:rentalApproved', function(rental) end)
AddEventHandler('bxnde-billboard:server:rentalRejected', function(rental, note) end)
AddEventHandler('bxnde-billboard:server:rentalStarted', function(rental) end)
AddEventHandler('bxnde-billboard:server:rentalEnded', function(rental) end)     -- stopped by an admin or the board was deleted
AddEventHandler('bxnde-billboard:server:rentalExpired', function(rental) end)
```

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-billboard:client:menuOpened', function(view) end)
AddEventHandler('bxnde-billboard:client:menuClosed', function(view) end)
AddEventHandler('bxnde-billboard:client:refresh', function() end)              -- settings synced
AddEventHandler('bxnde-billboard:client:boardsUpdated', function(count) end)
```

## Update check

A few seconds after start the resource asks the bxnde store for its newest version and prints the answer in the server console (up to date, or the versions and changes you are missing with the download link). Only the resource name and the running version are sent. Turn it off for every bxnde resource with `set bxnde_versioncheck 0`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
