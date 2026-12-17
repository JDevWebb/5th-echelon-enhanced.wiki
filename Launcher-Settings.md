# Launcher Settings

**Settings** has eleven sections, listed on its left. Most players never need to change anything here: the defaults are what the setup chose for you.

If another program set up your game (a community's own app, say, through `uplay.override.toml`), the launcher says so, and its server, account and network settings are read-only here: change them in that program.

- [Game](#game)
- [Network](#network)
- [Servers and accounts](#servers-and-accounts)
- [Identity and friends](#identity-and-friends)
- [Notifications](#notifications)
- [Save game](#save-game)
- [5th Echelon client](#5th-echelon-client)
- [Advanced](#advanced)
- [Display](#display)
- [Feedback](#feedback)
- [About](#about)

## Game

<p align="center"><img src="images/settings-game.png" width="720" alt="Settings, Game: the game folder with Choose folder and Open folder; Options with the renderer, the overlay and its key, joining invites automatically, and the game options"></p>

**Game folder:** where the launcher found the game (the folder with the game's `.exe`, usually `…\src\SYSTEM`). **Choose folder…** picks another; **Open folder** opens it. With more than one copy installed, **Other installs found** lets you switch.

**Options:**

| Option | What it does | Default |
|---|---|---|
| **Renderer** | **DirectX 11 (recommended)** or **DirectX 9**. Only shown when both versions of the game are installed. From 0.5.0 it says which the game last ran with, *The game last ran with DirectX 11*, and in amber why when that isn't the one picked here: Steam started it and chose itself, or it was started from somewhere else (a shortcut, Ubisoft Connect). Start it with **Play** for the Renderer to hold | DirectX 11 |
| **In-game overlay, opened with** | The [overlay](The-In-Game-Overlay) for friends, invites and match settings, and the key that opens it: F1 to F12, Insert, Home, End, Page Up or Down, Pause, Scroll Lock or <kbd>`</kbd>. A function key on most laptops needs <kbd>Fn</kbd> | On, F5 |
| **Join invites automatically** | Accept invites as soon as they arrive, without pressing anything | Off |
| **Start the game through Steam (for Steam Input and controllers)** | Windows, Steam copies only. Steam applies Steam Input (controller layouts, Xbox 360 pads and the rest) only to games it starts: with this on, **Play** asks Steam to start the game. Steam then picks DirectX 9 or 11 (its Play menu or launch options), and the launcher can't tell from the game's exit whether it crashed. If Steam can't be started, the launcher starts the game itself and says so | Off |
| **Start without Ubisoft Connect** | Windows, from 0.5.0. The game starts without opening Ubisoft Connect. Saves and achievements work as before, and so does everything 5th Echelon does; what you lose is Ubisoft's own overlay. Offered only once the game has started through Ubisoft Connect and signed in to a server on this PC (until then this says so). Under Wine and Proton the game always starts without it | Off |
| **Remove negative mouse acceleration** | The game caps how far the view turns in one frame, so fast flicks turn less than slow ones. This widens that cap far past any real movement, so aiming is 1:1, while a bad input spike still can't flip the camera. Greyed out while Fusion Fix's own `DisableNegativeMouseAcceleration` is on (set that to 0 in `SplinterCellBlacklist.FusionFix.ini`, or `SplinterCellBlacklist.FusionMod.ini` for its older FusionMod, to use this one; it keeps the spike limit, which matters under Proton) | Recommended on (you choose, see below) |
| **Brighten the picture** | The game caps its brightness low, which looks dark (under Proton especially). This lifts the cap and sets a brighter picture by editing `Blacklist.ini` while the game is closed; **Brightness** sets how bright (0.60 to 1.00). Turning it off puts the original values back. Locked while the game runs | Off |
| **Disable automatic climbing (Active Sprint)** | Sam stops climbing and vaulting over edges by himself when you sprint into them: climbing is only ever manual. Takes effect the next time the game starts; locked while it runs | Off |
| **Holographic sight fix (Spies vs Mercs mercs)** | From 0.5.9. The holographic sight and the red dot swap sight models, as the community's holographic sight fix does: the holographic gets the red dot's, the red dot the holographic's (pick the red dot for the old holographic look). Only the sight models change. Takes effect the next time the game starts; locked while it runs | Off |
| **Quick-drop EMP on the whistle key (Spies vs Mercs Classic)** | From 0.5.9. A spy in Spies vs Mercs Classic drops their EMP with one press of the whistle key (Z by default), as well as the game's double tap. The Blacklist rules' EMP grenade isn't changed. Your key bindings stay as they are. Takes effect the next time the game starts; locked while it runs | Off |
| **Mouse turning the same at any frame rate** | From 0.5.10. Above 60 fps the game turns less for the same mouse movement, so turning feels slow and many players cap their frame rate. This scales the mouse's turn so it turns as it does at 60 fps, whatever the frame rate. Only the mouse: controllers are left alone. Takes effect the next time the game starts; locked while it runs | Recommended on (you choose, see below) |
| **No camera shake** | From 0.5.10. The camera no longer shakes from explosions, hits and the like. Only your view: nothing changes for other players. Takes effect the next time the game starts; locked while it runs | Off |
| **Wider field of view** | From 0.5.10. You see 10 degrees more to each side than the game's own view. Only your view: nothing changes for other players. Takes effect the next time the game starts; locked while it runs | Off |
| **Fix slow Spy turns at high FPS** | From 0.5.10, by [Avraham33333](https://github.com/Avraham33333). Above 60 FPS, turning can slow down while moving upright, crouching or sprinting with a keyboard or controller. It restores normal turning for your character in the campaign and co-op, and for Spies in every Spies vs Mercs mode; mercs keep their usual movement. Takes effect the next time the game starts; locked while it runs | Off |
| **Client log detail** | How much the client writes to `bl-tracing.log`: Error, Warning, Info, Debug or Trace. Raise it only when asked to, for a bug report | Info |
| **Extra command line** | Unreal Engine options passed to the game | Empty |

**New game options:** options that change how the game plays (mouse acceleration, brightness and automatic climbing from 0.4.5; the holographic sight fix and the quick-drop EMP from 0.5.9; the three former Beta options and the high-FPS Spy turning fix from 0.5.10) are offered once: in the setup on a first run ([Getting Started](Getting-Started#5-choose-your-game-options)), and in a **New game options** window after the update that brings them, with what we recommend already chosen. Until you've chosen, they're off, and Play waits for your answer. Change them here any time.

### Beta features

From 0.4.6 to 0.5.9 there was a **Settings › Game › Beta features** section. It is gone in 0.5.10: mouse turning, no camera shake and the wider field of view are now standard **Game** options above, and no beta features remain.

On Linux with Steam it notes *"Runs through Steam and Proton; Play asks Steam to start it."*, and on a CPU with more than 16 threads it shows the Steam launch options the game needs, with **Copy** (see [Linux and Steam Deck](Linux-and-Steam-Deck#cpus-with-more-than-16-threads)).

## Network

<p align="center"><img src="images/settings-network-test.png" width="720" alt="Settings, Network: Internet play set to Automatic with the router port option on; Check this network; the connection test with all eight parts passing; and the Network adapter card"></p>

### Internet play

How other players reach this PC. See [Playing Over the Internet](Playing-Over-the-Internet) for how it works.

| Mode | When to use it |
|---|---|
| **Automatic** (default) | Almost always. The server tells the game your public address, so players connect directly; when your router can't be reached, play goes through the server's relay |
| **Always through the server** | When direct connections fail for you even though the test passes (a firewall or a second router in front of you). All match traffic goes through the server, with a little more delay |
| **LAN or VPN only** | Everyone is on one LAN or one VPN, and you want the game's original behaviour: it advertises only your local address |

**Open the game's port on the router (UPnP / NAT-PMP)** (on by default) asks your router to forward UDP 13000 to this PC while the game runs (with PCP too, for routers that offer only that), and removes it afterwards.

On **Automatic**, the launcher remembers what each network you play on allows, and says so here (*"On this network, other players reach you directly"*, or *"through the relay: …"*). **Check this network** checks it again now; it's also checked the first time on a network, then weekly. Where you can't be reached directly, your games start on the relay at once.

### Connection test

**Run the test** checks each part of the connection in turn. Run it with the game closed: the game holds ports the test needs.

| Step | What it checks |
|---|---|
| **Config server (port 80)** | The server's configuration answers (the game always uses port 80) |
| **API and account** | The launcher's API answers and your account signs in |
| **Game service sign-in** | Signing in to the game service, the way the game does (UDP 21126) |
| **How players reach this PC** | Whether other players can reach you: **Direct**, **Direct, router port opened**, or **Through the server's relay** |
| **Internet play helper** | The server's NAT helper answers (UDP 21128–21129) |
| **VPN adapters** | A VPN adapter that's on and may carry your matches (Radmin VPN, Hamachi, ZeroTier, Tailscale, WireGuard…) |
| **Game's match port (UDP 13000)** | Another program holding the game's match port |
| **Windows Firewall** | A rule keeping the game out. **Allow the game** fixes it, after one Windows permission prompt |

Every result, and what to do about it: [Playing Over the Internet › The connection test](Playing-Over-the-Internet#the-connection-test).

### Relays

From 0.5.9, on a network with relays (like the community network), **Relays** lists each relay your server offers: its name, its region and your ping to it, nearest first. A relay that didn't answer shows *no answer* and comes last. The relay the next start uses is marked *picked*, or *in use* while the game runs; relays within 15 ms of the best are marked *tied*.

The list is to look at only: you can't choose a relay. The nearest is chosen automatically at each start, and among relays within 15 ms of the best, the server's order (busiest first) decides. The list is measured when the game starts, or with **Test again**, which picks the same way a start does.

- **This server has its own relay only:** the server offers no other relays (a server of your own, or one before the matchmaking server), and the game always uses its own.
- **The server didn't answer:** the list it gave last, saved on this PC, is shown, and said to be.
- **Not measured: you're using the tunnel:** the game goes through the server over HTTPS (see [Through HTTPS](#through-https)), and the relays can only be pinged over UDP.

A report sent from the launcher carries the list (relay ids, regions and pings).

### Network adapter

The game uses one network adapter for matches. **Automatic (the one that reaches the server)**, the default, picks the adapter that reaches your server each time the game starts, so switching between Wi-Fi and Ethernet doesn't matter, and a VPN adapter isn't used by mistake.

Pin an adapter only if your group plays over a VPN on purpose. Then **Don't start the game without this adapter** stops the game playing over the wrong network when the VPN is off.

### Through HTTPS

Where the game's traffic (UDP) is blocked, as on some mobile data, the game goes through the server over HTTPS instead; the launcher checks each time you press Play, and says so when it does. **Always go through HTTPS** (off by default) turns it on for a connection that loses most of the game's traffic without blocking it. It's slower than usual. See [Playing Over the Internet](Playing-Over-the-Internet#where-the-games-traffic-is-blocked-https).

### Signing in

Where your connection to the server keeps losing its answers, the game signs in through the relay near you instead (from 0.5.5, on a network with relays): the game notices, and from the next start that network signs in through the relay for a week. If the server doesn't answer the launcher at all but the relay near you does, the launcher and the game go through the relay straight away, for as long as the launcher runs. **Always sign in through the relay near you** (off by default) does it on every network. Slower to sign in than directly when the direct way works. See [Playing Over the Internet](Playing-Over-the-Internet#signing-in-through-the-relay-near-you).

## Servers and accounts

<p align="center"><img src="images/settings-accounts.png" width="720" alt="Settings, Servers and accounts: the account on scbl.jdevwebb.net with its name and a hidden password, Show passwords, and Rename and Remove"></p>

Every server you have an account on, with its name and password (**Show passwords** to see them; you never need to type them).

- **Rename** gives you a new name on that server. Friends, blocks and invites carry on. Restart the game if it's running.
- **Use** makes that server the current one.
- **Remove** forgets the server and its saved account on this PC. The account itself stays on the server; your identity finds it again if you connect later.

## Identity and friends

<p align="center"><img src="images/settings-identity.png" width="720" alt="Settings, Identity and friends: your identity with Copy to move it to another PC, Import with Use this identity, and the server directory (the community network)"></p>

- **Your identity** and its short id. **Copy to move it to another PC** copies it as text. Anyone with that text can sign in as you on every server, so keep it private.
- **Import:** paste an identity copied from another PC and press **Use this identity**. Do this **before** connecting to any server on the new PC. Full steps: [Moving to another PC](Your-Account-and-Identity#moving-to-another-pc).
- **Server directory:** where the server menu's list comes from: the community network's unless you joined another network (a launcher that saved one of its older addresses moves over by itself). It must be an `https://` address. Most players never touch it; the **Servers** screen changes it for you.

## Notifications

When a [chat](Chat) message pops up in the corner of the game, for each room: **Global**, **Lobby** and **Messages from friends**, each **Never**, **Only mentions** (messages that name you, @name), **Outside matches** or **Always**. Unless you change it: Global outside matches, Lobby and friends always. *Outside matches* keeps Global quiet while you play, and still tells you when someone names you. Invitations and friend requests always pop up.

## Save game

<p align="center"><img src="images/settings-save.png" width="720" alt="Settings, Save game: when it was last saved, its progress and backups, its path, Back up now and Open folder; and Bring in another save: From Ubisoft Connect, A save file and New rank 5 save"></p>

Where your save is and how much XP it has (rank 5 is 6,600 XP; it says when it's below rank 5).

- **Back up now** copies it next to itself, with the time in the name.
- **Import from Ubisoft Connect** (shown when it finds a Ubisoft Connect save) brings that save over.
- **Import a save file…** takes a save from another PC, Ubisoft Connect's `1.save`, or one of the launcher's backups. Your current save is backed up first.
- **New rank 5 save…** replaces your save with a new rank 5 one, after backing it up.
- **Open folder** opens the save folder.

More: [Save Games](Save-Games).

## 5th Echelon client

<p align="center"><img src="images/settings-client.png" width="720" alt="Settings, 5th Echelon client: Installed, the version this launcher carries, and Uninstall"></p>

Whether the client (the game's `uplay_r1_loader.dll`) is installed, and the version this launcher carries.

- **Install** installs it (the setup does this for you).
- **Uninstall…** puts the game's own DLL back, so the game no longer connects to 5th Echelon servers. See [Undoing the install](Files-and-Folders#undoing-the-install).

## Advanced

<p align="center"><img src="images/settings-advanced.png" width="720" alt="Settings, Advanced: the Hooks card with All hooks and a switch for each hook"></p>

**Leave these alone unless you're debugging, or someone helping you asks.**

- **Hooks:** which parts of the game the client patches, and extra logging (e.g. *Log storm udp packets*, *Log RMC messages*).
- **Write the game's data version (bl-dataversion.txt):** for working out why two copies of the game refuse each other ("a different version of the game"). Off by default.

## Display

<p align="center"><img src="images/settings-display.png" width="720" alt="Settings, Display: the Look (Dark, Light, As the system); Starting, with Start with Windows on and In the tray chosen; and Size, with minus and plus buttons, 100 % and Full screen (F11)"></p>

**Look:** dark, light, or as your system is.

**Starting:** **Start with Windows** (off by default; on Linux, **Start when I sign in**) starts the launcher when you sign in, so friends and invitations reach you. On Windows, choose **Minimised** (in the taskbar) or **In the tray** (no window until you click its icon in the notification area; its right-click menu opens the launcher or quits it). Windows' Startup apps can turn it off too.

**Size:** make everything bigger or smaller (70 % to 160 %; also <kbd>Ctrl</kbd> + and <kbd>Ctrl</kbd> −, and <kbd>Ctrl</kbd> 0 to reset), and **Full screen (F11)**.

## Feedback

<p align="center"><img src="images/settings-feedback.png" width="720" alt="Settings, Feedback: While you play, After a game, Report a problem with Send feedback, and Your reports"></p>

- **While you play: Send the game's diagnostics to the server.** The game sends the server its warnings, errors and network events, and what it's doing (a few lines a minute at most), so the server's admins can see why a join or a connection failed. When something goes wrong, the server can also ask for the 15 minutes of the game's log before it, at most once an hour (never the whole log). From 0.5.0, when the game crashed or froze, it says so at its next start: where in the game's code, the details a fix needs, and how the crash fixes did ([more](Reporting-a-Problem#when-the-game-crashes-or-freezes)). All of it is hidden as a report is. Turning this off stops all of it.
- **After a game: Ask me how my games went.** After a game where something went wrong, and now and then otherwise, the launcher asks how it went.
- **Fair play: bans hold for the PC** and **Fair play: what the game checks** say what the fair play checks look at and send: see [Fair play](#fair-play) below.
- **Report a problem: Send feedback** sends a report now, with your logs if you agree. See [Reporting a Problem](Reporting-a-Problem).
- **Your reports:** the reports you've sent, with the admins' replies. A notice says when a reply comes.

Your PC's name, your user folder and your internet address are hidden before anything is sent.

### Fair play

From 0.5.0, on servers that run 0.5.0. These checks only report: nothing happens to your game or account because of them. What they find goes to the network's admins to look at.

- **What the game checks:** that the game's clocks run at real time (a speed hack makes them run fast), and that the game's code is as it shipped, apart from 5th Echelon's and Fusion Fix's own changes. When the game signs in, it also sends one-way hashes of the game's own files that change play (its executables and DLLs, Ubisoft's DLL, the script and data packages) and the names of other such files next to them (a loose `.ini`, a mod's DLL), so the admins can see a copy that differs from everyone else's. Nothing outside the game's folder is looked at.
- **Known cheats and cheat tools** (0.5.8): a change to the game's code at a place a public cheat table or trainer changes is reported with the cheat's name. While Blacklist runs, the game also looks for known cheat tools running beside it (Cheat Engine, game trainers) and tells the admins only the names of those it finds, never a list of your programs: trainers that change the game's memory from outside can't be seen any other way. The launcher tells you this once. Tools that only unlock items and maps aren't counted.
- **Values a trainer holds** (0.5.8): your game notices on your own character ammo that doesn't go down as you fire, health put back right after a hit, an execute meter that stays full, a gadget listed twice, and a move further at once than running could take you.
- **Less noise** (0.5.9): the weapon check reads only your own weapons (0.5.8 read every character's, and reported other players' guns), and health counts as held only when a real hit is put back (a tenth of your health or more, nine tenths of it back within half a second), not the game's own small rises. 0.5.8's reports of that kind aren't counted against anyone.
- **Less noise** (0.5.10): the code check reports a change only when a byte differs (it no longer says "0 bytes changed"), a character is no longer reported with another player's name, unlimited ammo the game itself gives a weapon is ignored, and a gap of more than three minutes between a game's match-state messages is no longer taken for stopped checks.
- **Witness reports:** your game watches how fast the other players' characters move, and tells your server of any faster than the game allows. One player's word counts for nothing: the admins see it only once two players on different PCs and networks saw it, in two matches.
- **Match recordings:** your game records each match (where every character was, faced and shot) to the game folder's `replays`, and each finished one also goes to your server, which keeps it for the admins to watch when a match is reported. Recordings are kept for fair play reviews and deleted when they're no longer needed (see [How long is it kept?](FAQ#how-long-is-it-kept)). See [Files and Folders › Match recordings](Files-and-Folders#match-recordings).
- **Bans hold for the PC:** when the launcher and the game sign in, they send your server one-way hashes of this PC's hardware ids (never the ids themselves), and the server adds a hash of the network you're on (never your address). A banned player's PC is banned too, with any account, for as long as that ban runs. The network keeps these for 180 days after you last played, or while a ban runs, and deletes them with your account.

Witness reports and recordings are on for everyone, and on the community network they're part of playing: they can't be turned off there. On a server of your own you can turn them off with a line in `uplay.toml` in the game folder, with the game closed. Put it near the top, above the first line in square brackets (such as `[User]`), or it isn't read:

| Line | What it does |
|---|---|
| `WitnessReports = false` | No witness reports |
| `ReplayRecording = false` | No match recordings |
| `ReplayUpload = false` | Recordings stay on this PC |
| `NetCapture = false` | No traffic captures beside the recordings |

Witness reports and recordings work with DirectX 9 and 11.

## About

The launcher's version and whether it's up to date, with **Check for updates**, **What's new** (the latest release's highlights again), the source on GitHub and the release notes. Below that, who makes it:
- **Developed by** JDevWebb, who builds the launcher, the servers and the game client, and runs the community network.
- **Support the community servers:** 5th Echelon Enhanced is free, and always will be. If you'd like to, you can chip in towards hosting the community servers (a matchmaking server in Canada, and relays in Germany, Canada, California, Chile, Singapore and Australia: about US$50 a month) on [Ko-fi](https://ko-fi.com/jdevwebb). It's entirely optional, and there are no perks: everyone plays the same either way.
- **Built on 5th Echelon:** unixoide created 5th Echelon, reverse-engineered the game's online services and wrote the original server, launcher and game hook.
- **Contributors**, and every player who reports a problem, sends a log or tests a release.
