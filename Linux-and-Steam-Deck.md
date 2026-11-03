# Linux and Steam Deck

Blacklist runs under Proton (Steam) or Wine (Lutris, Heroic…), and 5th Echelon works there too. The client detects Wine and fills in what Wine leaves out:
- the network check behind *"The Splinter Cell Blacklist service is not available"* (thanks to [Thiago's fix](https://github.com/unixoide/5th-echelon/pull/128));
- starting without Ubisoft Connect.

## With the Linux launcher (recommended)

1. **Download `launcher-linux-x86_64`** from the [latest release](https://github.com/JDevWebb/5th-echelon-enhanced/releases/latest) and make it executable:
   ```sh
   chmod +x launcher-linux-x86_64 && ./launcher-linux-x86_64
   ```
   On a Steam Deck, do this in **Desktop Mode** (Steam button › Power › Switch to Desktop). On its first start it fetches the launcher's new interface from the same release, and opens it from the next start ([below](#the-new-and-the-classic-interface)). To skip the wait, download `launcher-tauri-linux-x86_64` too and put it beside it.
2. **Never started the game on this PC? Start it once from Steam, then quit.** Proton creates the game's Wine files only on the first start, and your save goes in there. Until then the Status tab says **Start the game once first**.
3. **Choose a server and press Connect**, as on Windows ([Getting Started](Getting-Started)).
4. **Press Play.** Steam games start through Steam, with Proton. Other installs start with `wine` in their own prefix, or from the app you installed them with.

**On a Steam Deck** you need Desktop Mode only for the setup. The client is installed in the game's own folder, so afterwards just play from your library in **Game Mode**.

### The new and the classic interface

From 0.4.8 the launcher has a new look ([The Launcher](The-Launcher)). On Linux, `launcher-linux-x86_64` is the program you start, and it opens the new interface where it can:

- **The new interface** is a second file beside it, `launcher-tauri` (`launcher-tauri-linux-x86_64` in the release). On its first start the launcher fetches it from its own release in the background, checked against the release's signed checksums as updates are, and opens it from the next start. It needs **WebKitGTK 4.1**, which SteamOS and most current desktops have.
- **The classic interface** (the launcher as before 0.4.8) opens instead in **Game Mode** on the Steam Deck (gamescope), where WebKitGTK 4.1 is missing, if the new one fails as it starts, or if you choose it.
- **Switching:** **Settings › Display › Use the classic interface** in the new one; **Settings › Display › Use the new interface (from the next start)** in the classic one.

Both use the same settings, accounts and identity. In the classic one, **Manage friends** under the Friends card opens a Friends window with the new one's sections: your friends, requests both ways, finding players and who you've blocked.

### Where it looks for the game

- Steam: native (`~/.local/share/Steam`, `~/.steam/steam`), **Flatpak** and **Snap**, and every Steam library, SD cards included.
- Ubisoft Connect inside `~/.wine`, Lutris prefixes in `~/Games/`, and Heroic prefixes.
- Anywhere else: **Settings › Game › Choose folder…**, the folder with `Blacklist_DX11_game.exe` (`…/src/SYSTEM`).

## CPUs with more than 16 threads

Under Wine, the game can **freeze at start** on a CPU with more than 16 threads, with or without 5th Echelon. The fix is a Steam launch option. The launcher's Status tab (**Set the game's Steam launch options**) and **Settings › Game** show it, with a **Copy** button.

In Steam: right-click Splinter Cell: Blacklist › **Properties** › **Launch options**, and paste:

```
WINE_CPU_TOPOLOGY=16:0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15 %command%
```

When the launcher starts the game with Wine itself (not through Steam), it sets this for you.

## With `launcher.exe` inside Proton

The Windows launcher also runs under Proton:
1. Add `launcher.exe` to Steam as a non-Steam game.
2. Make it use **the game's own prefix**, so settings and saves end up where the game looks. Set its launch options to:
   ```
   STEAM_COMPAT_DATA_PATH="<your Steam library>/steamapps/compatdata/235600" %command%
   ```

It then starts the game directly, CPU fix included. This route is less tested than the Linux launcher; reports are welcome.

## Without a launcher

Everything the launcher does can be done by hand:
1. Rename the game's `uplay_r1_loader.dll` (in `src/SYSTEM`) to `uplay_r1_loader.orig.dll`, and put the one from a release in its place.
2. Write `uplay.toml` there, or `uplay.override.toml`, with the server and your account. See [Setting up the game from another tool](https://github.com/JDevWebb/5th-echelon-enhanced#setting-up-the-game-from-another-tool).

## Where things are on Linux

| | Path |
|---|---|
| Launcher settings, identity, log | `~/.config/5th-Echelon/` |
| Game settings and logs | The game folder: `uplay.toml`, `bl-tracing.log` |
| Save (Proton) | `<Steam library>/steamapps/compatdata/235600/pfx/drive_c/users/steamuser/AppData/Roaming/5th-Echelon/Saves/` |

Saved passwords stay readable in `uplay.toml` on Linux (Wine prefixes can't share Windows' encryption keys); the file is readable by your user only.

## Linux problems

| Problem | Fix |
|---|---|
| **"The Splinter Cell Blacklist service is not available"** | The 5th Echelon client isn't installed in this copy: press **Fix everything** in the launcher. Check **Settings › Game** shows the copy you actually play |
| The game freezes at the start | [CPUs with more than 16 threads](#cpus-with-more-than-16-threads) |
| **Start the game once first** won't go away | Start the game from Steam and quit it from its main menu, then **Check again**. Check the launcher found the right Steam library |
| **"Couldn't start the game: couldn't run wine"** | The copy isn't from Steam, and `wine` isn't installed: start the game from the app you installed it with (Lutris, Heroic) |
| The launcher won't open its window | The classic interface needs working graphics (OpenGL). In a virtual machine, turn on 3D acceleration or install its graphics driver |
| The new interface never opens, only the classic one | It needs WebKitGTK 4.1: install it from your distribution (on Debian and Ubuntu, `libwebkit2gtk-4.1-0`). Check `launcher-tauri` is beside `launcher-linux-x86_64`, and that **Use the new interface** is on in Settings › Display. In Game Mode the classic one is always used |
