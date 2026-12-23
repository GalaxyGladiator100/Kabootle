<div align="center">

# Kabootle

**Every game you own, in one place.**

One dark, fully themeable library for Steam, Riot, Minecraft and everything else on your Windows PC.

[**Download for Windows**](https://github.com/GalaxyGladiator100/Kabootle/releases/latest)

![Kabootle home screen](docs/kabootle-home.png)

</div>

## What it does

Kabootle pulls the games from your launchers into one library, so you can find and start anything from a single window. It doesn't replace your launchers: Play still goes through Steam, the Riot Client or the Modrinth App, so your saves, sign-ins and updates stay where they are.

### One library
- **Steam, Riot, Minecraft, Xbox app, Epic, GOG, EA app, Ubisoft Connect and Battle.net** games in one grid, plus anything else you add by hand (`.exe`, shortcut or link).
- Your **whole Steam library**, not just what's installed, including **Steam Family** games with a "Shared by" label. Switch to installed-only any time.
- Games you own on more than one launcher can be merged into one tile.
- Favorites, search, sorting, filters and a "Jump back in" row of recently played games.
- **Collections**, **5-star ratings** (halves too), notes and your own **cover art** for any game (with optional SteamGridDB art).
- **Pick for me** when you can't decide what to play.
- Export your whole library to a spreadsheet (CSV).

### Playing
- **Playtime tracking** for every game, even ones you start outside Kabootle.
- **Quick launch** with `Ctrl + K`: type a few letters, press Enter. `Ctrl + Alt + Space` opens it from any window, even over a game.
- **Per-game launch options**, and Kabootle can minimize itself while you play and come back when you're done.
- **Big picture mode** for the TV, and full **controller navigation** (Xbox-style controllers).
- **Discord status** shows what you're playing, with art and time played.
- **Game pages** with trailers, achievements, Steam news and patch notes, screenshots and clips, and time to beat.
- A Stats page for your playtime, and a Friends page showing what your Steam friends are playing.

### Console games
- Add your own game folders, and Kabootle sorts them by console, finds box art and tracks playtime.
- **NES, SNES, Game Boy, Game Boy Color, Game Boy Advance, Genesis, Master System and Game Gear** games play right inside Kabootle, with nothing else to install. You get save states, fast forward, and keyboard or controller input for two players.
- Newer consoles open in emulators you already have, such as RetroArch, Dolphin, PCSX2, DuckStation, RPCS3 and PPSSPP.
- Kabootle doesn't include or download any games or BIOS files.

### Media
- Open Discord, Spotify and your streaming sites from one page, and add your own apps and links.
- **Now playing** controls for whatever is making sound, on the page and in the tray.
- See who's live on Twitch and what's new from your YouTube subscriptions.

### Steam
- Installed games show up straight away with no sign-in.
- Sign in on Steam's own login page (inside the app) to load everything you own and your Family library.
- Install progress on game tiles, and optional wishlist and downloads tabs.

### Riot
- **League of Legends** and **VALORANT** launch through the Riot Client.
- **One-click account switching**: save each account once, then switch (and launch) in one click.
- Your stats read from the Riot clients on your PC.

### Minecraft
![Minecraft page](docs/kabootle-minecraft.png)

- Java Edition plays through your **[Modrinth App](https://modrinth.com/app)** profiles, started straight from Kabootle. The Modrinth App handles your Microsoft sign-in.
- Browse and install **mods, resource packs and shaders** from Modrinth (with required dependencies), check for updates, and turn content on and off.
- Fabric and Quilt are supported. Forge and NeoForge are not yet.
- Bedrock, Dungeons and other Minecraft games from the Xbox app sit on the same page.
- Playtime counts every launcher's logs on your PC, not just Kabootle's.

### Make it yours
- **Arrange the sidebar:** hold a tab to remove it, or keep holding and drag to move it.
- **Change any keyboard shortcut**, or turn it off.
- **13 themes** (Midnight, Crimson GX, Catppuccin Mocha, Tokyo Night, Nord, Dracula, Rosé Pine, Gruvbox, Cyberpunk, Emerald, Deep Ocean, Sunset Amber, OLED Black), any accent color, and fine-tuning for every color. Share a theme as a code.
- Backgrounds (solid, glow, animated aurora or your own image), frosted glass, fonts, interface size, corner roundness, density, card size and card style.
- **7 interface sound packs** (Soft Pop, Glass, Mechanical, Synthwave, Bubbles, 8-bit, Whisper) with volume, pitch and per-action toggles. Don't like sounds? One switch turns them off.
- Lives in the system tray, with optional start with Windows.
- Extras to try in **Settings > Labs**, like free games to claim and a phone companion for your home Wi-Fi.

### Your data, backed up
- **Sign in with Google** to back up your settings, ratings, collections, favorites, playtime and in-game saves of console games to a private app folder in your Google Drive. Kabootle can't see your other Drive files.
- Restore it on a new PC or after a reinstall in one click.
- Steam and Riot sign-ins never leave your PC, and they're encrypted with Windows' own protection for your user account.

## Install

1. Go to the [**latest release**](https://github.com/GalaxyGladiator100/Kabootle/releases/latest).
2. Download **`Kabootle_x.y.z_x64-setup.exe`** (the `.msi` works too, if you prefer it).
3. Run it.

**"Windows protected your PC"?** Kabootle isn't code-signed with a paid certificate yet, so Windows SmartScreen doesn't recognise it. Click **More info**, then **Run anyway**. This only happens on the first install.

Kabootle needs **Windows 10 or 11** (64-bit). It uses Microsoft Edge WebView2, which is already part of Windows.

### First run
Pick a look, the main settings and your sidebar tabs, then take a short tour. Then:
- **Steam:** your installed games are already there. Go to Settings > Accounts & connections and sign in to Steam to see your whole library and Family games.
- **Riot:** League and VALORANT appear if the Riot Client is installed. Sign in to an account in the Riot Client, then save it in Kabootle to switch to it later.
- **Minecraft:** install the [Modrinth App](https://modrinth.com/app) and make a profile there. Kabootle finds it and asks which one is your vanilla profile.
- **Anything else:** press `Ctrl + N` to add a game.

## Updates

Kabootle checks for a new version shortly after it starts. When there is one, you get a heads-up, and one click downloads it, installs it and restarts Kabootle. You can also check any time in **Settings > General > Updates**. Every update is signed, and Kabootle won't install one that isn't.

You don't need to come back to this page to update. The [releases page](https://github.com/GalaxyGladiator100/Kabootle/releases) lists every version.

## FAQ

**Is it free?**
Yes.

**Does Kabootle replace Steam, the Riot Client or the Modrinth App?**
No. Those still need to be installed. Kabootle finds your games, shows them together and asks the right launcher to start them.

**Is my Steam or Riot password stored?**
No. You sign in on Steam's own page, and Kabootle keeps only the session Steam gives it (encrypted on your PC). Riot account switching saves the Riot Client's own "stay signed in" files for each account, also encrypted. Neither is uploaded anywhere, including to your Google backup.

**Can Riot ban me for account switching?**
Kabootle only swaps the Riot Client's remembered sign-in while the client is closed, which is what community account switchers do. It never touches the games themselves. Riot can change how its client works at any time, though, so switching may break after a Riot update.

**Why do I need the Modrinth App for Minecraft?**
Signing in to Minecraft from a third-party launcher needs an app ID approved by Mojang. The Modrinth App already has one, so Kabootle hands Play to it.

**A game is missing. What do I do?**
Check the filters at the top of the library (installed only, hidden games). For Steam, make sure you're signed in under Settings > Accounts & connections. For anything else, add it with `Ctrl + N`. The same settings page shows whether each source is working and the last error if it isn't.

**Does it come with console games?**
No. You add game files you already have.

**Where are my files?**
Everything is in `%APPDATA%\Kabootle`. Kabootle keeps a daily copy of your library and settings for the last 7 days in its `backups` folder.

**How do I uninstall it?**
Windows Settings > Apps > Installed apps > Kabootle > Uninstall. To remove your data too, delete `%APPDATA%\Kabootle`.

**Does it work on Mac or Linux?**
Not yet. Kabootle is Windows only for now.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/GalaxyGladiator100/Kabootle/issues).

---

Kabootle is not affiliated with Valve, Riot Games, Mojang, Microsoft, Modrinth or any other launcher it works with. All game names and art belong to their owners. The built-in console players are TetaNES, Snes9x, Genesis Plus GX and mGBA, each under its own license.
