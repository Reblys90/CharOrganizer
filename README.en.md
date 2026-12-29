<img src="icon.png" width="96" align="right" alt="Char Organizer">

# Char Organizer

[Deutsch](README.md) | **English**

A Dalamud plugin for FINAL FANTASY XIV that keeps your characters tidy: manage hotbars, macros, HUD and gear sets, sync them between characters and back them up.

> **Use at your own risk.** The plugin changes hotbars, macros and the HUD layout. Back everything up first ("Backup" tab). Third-party tools are against the FFXIV User Agreement.

## Installation

1. Press **Esc** in game to open the system menu and choose **Dalamud Settings** (or type `/xlsettings`). Go to the **Experimental** tab.
2. Under **Custom Plugin Repositories**, enter this address, add it with **+** and save:
   ```
   https://raw.githubusercontent.com/Reblys90/PluginControl/main/repo.json
   ```
3. Choose **Dalamud Plugins** in the system menu (or type `/xlplugins`), search for **Char Organizer** and install it.

> **One address for everything:** this address shows [all plugins by Reblys](https://github.com/Reblys90/PluginControl/blob/main/README.en.md#all-plugins-by-reblys) in the installer, new ones too. Each can be installed on its own. With [Plugin Control](https://github.com/Reblys90/PluginControl) you can manage them all in one place, they appear there automatically.

**Open:** in the plugin installer under "Installed Plugins", click the open button at Char Organizer, or type `/charorg`.

With [Plugin Control](https://github.com/Reblys90/PluginControl) you can also use all of Char Organizer in its tab, without a separate window.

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
| **HUD** | Show and hide hotbars, move, align and reshape hotbars and HUD elements with the mouse, save layout points |
| **Macros** | Create bar, craft and class macros, sort and edit macros |
| **Sets** | Sort gear sets and drag them between groups (**Sets** → **Groups** → **Manage groups**) |
| **Backup** | Back up characters, restore them and load them on another PC, save installed Dalamud plugins and bring them back |

Hide the tabs you don't need under "Settings". The global size is there too, and every page can have its own.

The example pictures show the German interface, the English one has the same layout. Details may differ from the current version.

### Sync

<a href="bilder/sync.png"><img src="bilder/sync.png" width="380" alt="Sync, single selection"></a><br>
<sub>Example picture, click to enlarge</sub>

1. Source: a character, a template or a backup
2. Target: the character that receives everything
3. Choose what is copied
4. Preview: what will be replaced on the target
5. Start copying

### Craft macros

<a href="bilder/craft-makros.png"><img src="bilder/craft-makros.png" width="240" alt="Editing a craft macro"></a><br>
<sub>Example picture, click to enlarge</sub>

1. Paste a rotation or delete the whole code
2. View: all in one or by parts
3. Remove a single part
4. Finished macros with line count, click the icon to change it
5. Place them on a hotbar right away if you like
6. Copy the rotation for Teamcraft
7. Create the macros in game

- Paste a rotation from the clipboard, for example from Teamcraft. Names from other game languages are translated.
- "Check and clean up" removes headings, blank lines and stray text. You are asked about lines that don't fit.
- Long rotations are split into several macros of up to 15 lines. A preview shows what will be created.
- Each macro can have its own icon: abilities, items, crafters' and gatherers' scrips and more.

The result is a set of normal game macros. They work without the plugin, and you press each part yourself.

### Sorting macros

<a href="bilder/makros-sortieren.png"><img src="bilder/makros-sortieren.png" width="380" alt="Sorting macros"></a><br>
<sub>Example picture, click to enlarge</sub>

1. What happens when the target slot is already in use
2. Take macros from the source
3. Move macros with the mouse, right-click changes the icon
4. Edit the selected macro directly
5. Save or discard the change

### Editing hotbars

- **Ctrl + drag** moves, swaps or removes hotbar contents.
- **Dragging from the game**, for example from the macro or actions menu: the bar and target slot are outlined, even with the window closed. Can be turned off under "HUD" → "Options".
- **"Editing: on / off"** in the title bar decides whether the game's hotbar lock is respected.
- **"Undo"** reverts up to 10 hotbar changes.

### Backup

<a href="bilder/sicherung.png"><img src="bilder/sicherung.png" width="380" alt="Managing backups"></a><br>
<sub>Example picture, click to enlarge</sub>

1. List, save as ZIP or load again
2. Back up the logged-in character now
3. Choose what is backed up
4. How many automatic backups are kept per character
5. Tick several backups at once
6. Delete the ticked ones

### Saving plugins and bringing them back

For a new PC or a reinstall: "Backup" tab, pages "Save plugins" and "Bring back plugins". The list goes into a file, optionally also into the ZIP with all characters. Load it on the new PC, tick what is missing and install it all at once. Missing addresses are added after you confirm. Only confirm addresses you trust. "Check if still available" shows for each plugin whether it is still offered for the current Dalamud version. You can tick "Settings" for each plugin, the file then becomes a ZIP. They are read once and only written to your file. When you bring a plugin back, they are in place before it starts for the first time. On another PC you may have to choose folder paths in them again. Addresses and settings can contain personal access data, so don't share the file.

### Settings

- **Size:** global for all pages. At the top of each page you can choose its own size, which takes priority.
- **Visible tabs:** show or hide tabs and sub-tabs.
- **Switch in the server info bar:** "CO: on/off" next to clock and world toggles editing without opening the window.
- **Ask at login:** tells you when a character differs from the source.
- **Copy automatically at logout:** copies without asking when you log out the source character.

## All plugins by Reblys

**[See the list of all plugins](https://github.com/Reblys90/PluginControl/blob/main/README.en.md#all-plugins-by-reblys)**, it is updated automatically.

## News

<!-- neu:start (generated from CHANGELOG.md) -->

**Latest changes** (2026-12-29)
- **New:** In the "Backup" tab, save the list of installed Dalamud plugins and reinstall it with all addresses and, if you like, settings at one click on a new PC, with a check whether they are still available, show and hide hotbars in the plugin, also by right-click, fully usable in the Plugin Control tab, drag gear sets into another group and reorder groups, target slot is outlined when dragging from the macro or actions menu, short in-game guide
- **Improvements:** Clearer gear set list and interface, adjustable size per page and window, "Set menus" tab removed (macros already created stay)
- **Hotfix:** Outline when dragging from game windows now actually appears, fixed cut-off buttons and misaligned labels

<!-- neu:ende -->

## Bug or idea?

Please open an [issue](https://github.com/Reblys90/CharOrganizer/issues), ideally with the version number and a screenshot.

---

Not an official SQUARE ENIX product. FINAL FANTASY XIV © SQUARE ENIX
