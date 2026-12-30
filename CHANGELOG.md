# Changelog

All notable changes to OpenEmerge are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.5.0] - 2026-12-30

### Added

- A new livery asks which truck it's for, then opens that truck's textures. There's no code to write.
- **Choose the missing file…** on the Check page puts back a picture or sound your mod uses but doesn't have.
- **Share…** next to a truck's textures, **Paint the truck…** for liveries, and **Copy link** for mods on the Workshop.

### Changed

- The Share page lists what's done and what's left, with a button that takes you to each one. **Upload…** tells you what's missing instead of being grey.
- You choose who can see a new Workshop mod. Before, it was set to only you, so friends couldn't get it.
- The Details page only shows the name, who made it and the description. The rest is under **Show more options**.
- The Mod creator has **Back** and **Next** buttons.

### Fixed

- A livery that uses a picture that isn't in the mod no longer counts as ready to share, and the app warns you before you put it in the game.
- The About window is tall enough for everything in it, so it no longer scrolls.
- With larger text, windows open in the middle of the app again. Some could go off the bottom of the screen.

## [2.4.0] - 2026-12-30

### Added

- A full handbook in Help. Press F1 to open it. It covers everything in the app, and how to make every type of mod: vehicles, liveries, sounds, calls, maps, scripts and more, with examples you can copy.
- Search in Help, and a File reference with every setting for every type of file.
- F1 in the Code editor opens the page for the file you're working on.
- Save all of Help as one text file, to read anywhere or give to an AI that's helping you.

### Changed

- F1 used to open About. It's still in the Help menu.

## [2.3.0] - 2026-12-30

### Added

- **Liveries for vehicles from mods.** Every vehicle in your Mods folder and the Steam Workshop now has its own texture bundle, like the game's. Replace a texture with your own picture, use the panel outlines, and keep painting your picture in your own program. It's saved in your own mod, and the original mod is never changed or copied. Players need the vehicle's mod too.
- **Paint templates.** If you made the vehicle, you can include a blank paint template with it. Other people can save it, or start their livery from it.
- **Put in the game.** One button puts your mod in the game's Mods folder, or updates it there. The textures window says if it's in the game yet.
- The whole **Vehicles** list now shows every vehicle's textures next to it.

### Changed

- **One thin bar at the bottom.** It shows what's in the folder, what's selected and your mod. Click the folder type for more about it, or the version to see what's new. The buttons that were there are in the toolbar and menus.

### Fixed

- The loading screen came back for a few seconds after the explorer had opened. The explorer now appears once, when the loading screen has finished.
- Dragging the divider between two parts of a window left an empty gap instead of resizing them.
- The folder list no longer slides sideways and cuts off names when you pick a folder deep inside it.
- Starting OpenEmerge by opening a mod could leave the explorer stuck on the first page, with folders that didn't open.
- A picture put on a part that had only a plain colour, like a stripe, came out mixed with the old colour. It now looks like your picture.

## [2.2.1] - 2026-12-30

The first version anyone can download.

### Added

- **See everything in the game.** Look through EmergeNYC's vehicles, world, textures, sounds and files in one explorer, with a list, tags, favourites and a search over the whole game.
- **Look at any vehicle in 3D.** Turn it, open its parts, see its triangle count and wear any livery you have installed. Very detailed models get a warning.
- **Look inside the mods you have.** Vehicles from your Mods folder and the Steam Workshop open in 3D next to the game's own, wearing their own liveries. Their props, textures and sounds open too. For looking only: nothing can be saved out of somebody else's mod.
- **Make your own mods.** Turn on Edit mode to replace pictures, change settings and write scripts. The code editor knows every field of all 24 mod types in the official mod kit (1.2.0), suggests them as you type, and points out mistakes before the game does.
- **Create a mod.** Pick one of 24 types, from sirens and liveries to calls and scripts. The app makes its folder in your Mods folder, most with a small example to start from.
- **Share it from the app.** The Mod creator says what's required, checks the mod against the game's rules, and uploads it to the Steam Workshop through the Steam app you're signed in to. Or it saves one zip for anywhere else.
- **Look after your mods.** The Mods menu has My mods: every mod you have, whether it's on the Workshop, and whether you've changed it since. Open, update or delete them from there.
- **AI disclosure.** Every mod says how much of it AI made and where, before it's shared. Players see it in the description.
- **A guide for making and sharing a mod**, from the Help button on every step.
- **Install, check and export mods.** Everything goes into your own mod. The game's files are never changed.
- **100 loading screens to collect.** Pixel-art calls from 1998 for FDNY, NYPD and EMS, with a few surprises, and 14 more that only turn up on the right day of the year.
- **Three looks.** It starts light or dark, the same as Windows. Choose Light, Dark or 98 Mode yourself in Options.
- **Works for everyone.** Everything can be done from the keyboard, with bigger text, high contrast and less movement when you want them.
- **Install it or just run it.** One download, and it asks which you want. Installed, it has a Start menu entry and can be uninstalled in Windows Settings.
- **Updates inside the app.** See what's new, download while you work, and choose when it goes in. If a new version won't start, the old one comes back by itself.

[2.5.0]: https://github.com/pigeon-studios-uk/openemerge/releases/tag/v2.5.0
[2.4.0]: https://github.com/pigeon-studios-uk/openemerge/releases/tag/v2.4.0
[2.3.0]: https://github.com/pigeon-studios-uk/openemerge/releases/tag/v2.3.0
[2.2.1]: https://github.com/pigeon-studios-uk/openemerge/releases/tag/v2.2.1
