<img src="icon.png" width="96" align="right" alt="Char Organizer">

# Char Organizer

[Deutsch](README.md) | **English**

A Dalamud plugin for FINAL FANTASY XIV that keeps your characters tidy: manage hotbars, macros, HUD and gear sets, sync them between characters and back them up.

> **Use at your own risk.** The plugin changes hotbars, macros and the HUD layout. Back everything up first ("Backup" tab). Third-party tools are against the FFXIV User Agreement.

## Installation

1. Press **Esc** in game to open the system menu and choose **Dalamud Settings** (or type `/xlsettings`). Go to the **Experimental** tab.
2. Under **Custom Plugin Repositories**, enter this address, add it with **+** and save:
   ```
   https://raw.githubusercontent.com/Reblys90/PHCS-Test/main/repo.json
   ```
3. Choose **Dalamud Plugins** in the system menu (or type `/xlplugins`), search for **Char Organizer** and install it.

**Open:** in the plugin installer under "Installed Plugins", click the open button at Char Organizer, or type `/charorg` or `/phcs`.

**Update:** click "Update plugins" in the plugin installer.

There is also a short guide in game: **?** in the title bar or "Settings" → "Open guide".

The interface is German on a German game client and English on all others.

## First steps

1. **Back up:** "Backup" → "Manage backups ..." → "Save as ZIP", then choose "all characters".
2. **Let it learn names:** log in once with each character, so the plugin shows names instead of folder numbers.
3. **Pick a source:** under "Chars", set the character to copy from by default.

## Features

| Tab | What it does |
|---|---|
| **Sync** | Copy hotbars, macros, keybinds and HUD from a character, template or backup to other characters: everything, a selection, or only certain jobs and roles. Keybinds only for characters that are not logged in |
| **Chars** | Known characters and the default source |
| **HUD** | Move, align and reshape hotbars and HUD elements with the mouse, save layout points |
| **Macros** | Create bar, craft and class macros, sort and edit macros |
| **Sets** | Sort and group gear sets, and put them on a hotbar as a menu |
| **Backup** | Back up, restore, save as ZIP and load it on another PC |

Hide the tabs you don't need under "Settings". The global size is there too, and every page can have its own.

### Craft macros

- Paste a rotation from the clipboard, for example from Teamcraft. Names from other game languages are translated.
- "Check and clean up" removes headings, blank lines and stray text. You are asked about lines that don't fit.
- Long rotations are split into several macros of up to 15 lines. A preview shows what will be created.
- Each macro can have its own icon: abilities, items, crafters' and gatherers' scrips and more.

The result is a set of normal game macros. They work without the plugin, and you press each part yourself.

### Editing hotbars

- **Ctrl + drag** moves, swaps or removes hotbar contents.
- **"Editing: on / off"** in the title bar decides whether the game's hotbar lock is respected.
- **"Undo"** reverts up to 10 hotbar changes.

### Settings

- **Size:** global for all pages. At the top of each page you can choose its own size, which takes priority.
- **Visible tabs:** show or hide tabs and sub-tabs.
- **Switch in the server info bar:** "CO: on/off" next to clock and world toggles editing without opening the window.
- **Ask at login:** tells you when a character differs from the source.
- **Copy automatically at logout:** copies without asking when you log out the source character.

## New in recent versions

<!-- neu:start (generated from CHANGELOG.md) -->

**0.3.59**
- README: installation through the in-game menu, settings explained, news per version; also shown in the plugin installer

**0.3.58**
- Size: macro grid and fixed widths now scale, every page and window can be adjusted
- Global size under Settings, a page's own size takes priority

**0.3.57**
- Guide: introduction, tabs and sub-tabs fold out individually

**0.3.56**
- Short in-game guide in German and English: "?" in the title bar or under Settings
- New plugin icon

**0.3.55**
- "Experimental" and "Alpha" labels removed, README in German and English

**0.3.54**
- "Delete code" empties the whole rotation, with undo

**0.3.53**
- "Check and clean up" handles unneeded lines, unfitting lines and translation in one go

**0.3.52**
- Delete unneeded lines per part too; undo also covers removed parts

**0.3.51**
- "Delete unneeded lines" works with one click, "Choose" shows the list; the --- separator can be deleted too

**0.3.50**
- Icon picker: "Scrips" tab with scrips only, grouped by crafter, gatherer and Firmament

<!-- neu:ende -->

## Bug or idea?

Please open an [issue](https://github.com/Reblys90/PHCS-Test/issues), ideally with the version number and a screenshot.

---

Not an official SQUARE ENIX product. FINAL FANTASY XIV © SQUARE ENIX
