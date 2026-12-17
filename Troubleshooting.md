# Troubleshooting

Find your problem below. In nearly every case, start with these three:

1. **Look at the Status tab** on the launcher's Play screen and press the button under anything red. ([Status Checks](Status-Checks))
2. **Press Fix everything**, with the game closed.
3. **Run the connection test:** **Connection test** in the Status tab. ([how to read it](Playing-Over-the-Internet#the-connection-test))

If it's still wrong, [send a report from the launcher](Reporting-a-Problem) right after it happens: the server's admins see your logs next to what the server saw.

**Jump to:** [The launcher](#the-launcher) · [Setting up](#setting-up) · [Starting the game](#starting-the-game) · [Signing in](#signing-in) · [Joining and hosting](#joining-and-hosting) · [Friends and invites](#friends-and-invites) · [During a match](#during-a-match) · [Saves and unlocks](#saves-and-unlocks)

---

## The launcher

### The launcher won't start, or disappears

- **Windows "protected your PC":** **More info** › **Run anyway**.
- **It vanished after downloading, or after an update:** your antivirus quarantined it. Restore it and add an exclusion: [Antivirus Warnings](Antivirus-Warnings).
- **"The launcher couldn't open its window":** it needs working graphics drivers. Update your graphics driver; in a virtual machine, turn on 3D acceleration.

### The launcher is too small or too big

Resize the window, or press <kbd>Ctrl</kbd> + / <kbd>Ctrl</kbd> − (<kbd>Ctrl</kbd> 0 resets), or use **Settings › Display**. <kbd>F11</kbd> toggles full screen.

### My settings keep resetting

You're probably switching between this launcher and the original 5th Echelon launcher: both keep their settings in the game's `uplay.toml`, and each resets the other's. Use only this one. See [Coming from 5th Echelon](Coming-from-5th-Echelon#use-one-launcher).

---

## Setting up

### It can't find the game

The launcher looks in Steam, Ubisoft Connect and the usual folders on every drive. If your copy is elsewhere, press **Choose folder…** and pick the folder that contains `Blacklist_game.exe` or `Blacklist_DX11_game.exe`. That's usually:

```
…\steamapps\common\Splinter Cell Blacklist\src\SYSTEM
…\Ubisoft Game Launcher\games\Splinter Cell Blacklist\src\SYSTEM
```

*"&lt;folder&gt; doesn't contain Splinter Cell: Blacklist"* means it's the wrong folder: go into `src\SYSTEM`.

GOG and Epic copies aren't detected automatically; choose their folder by hand.

### "This game version isn't supported yet"

The game's `.exe` isn't one the client recognises, usually because it was modified. From 0.5.9 the client recognises two more builds of version 1.03, so a copy whose `.exe` differs from the known ones by a few bytes works after the update. Press **Try to identify**. If that fails:
1. Verify the game's files: Steam › right-click the game › Properties › Installed Files › **Verify integrity of game files** (or the same in Ubisoft Connect).
2. Check again. Still unsupported? [Open an issue](https://github.com/JDevWebb/5th-echelon-enhanced/issues/new/choose) with the hash the launcher shows.

### Connect fails

The activity bar at the bottom says why. The usual ones:

| It says | Fix |
|---|---|
| *"…" isn't an address this PC can find* | A typo, or your internet is down. Check the address |
| *… didn't answer in time* | The server is restarting or down, or your connection is having trouble. Check your internet connection and try again in a minute, or try another server |
| *… doesn't answer on port …* | The server is down or restarting. Try another server, or wait a few minutes |
| *… is N characters, and the game takes at most 27* | Use the server's IP address, or ask its operator for a shorter name |
| *Close Splinter Cell: Blacklist first* | Quit the game, then **Try again** |
| *uplay_r1_loader.dll is missing from the game folder* | Verify the game's files in Steam or Ubisoft Connect, then **Try again** |
| *&lt;server&gt; can't find accounts by player identity* | The server runs an old version. Ask its operator to update it |

All of them: [Error Messages](Error-Messages).

---

## Starting the game

### "The Splinter Cell Blacklist service is not available"

The game isn't using the 5th Echelon client. Check:
- the Status tab says **5th Echelon installed** (if not, press **Install** or **Fix everything**);
- **Settings › Game** shows the copy you actually play, if you have more than one;
- your antivirus didn't remove the DLL ([Antivirus Warnings](Antivirus-Warnings)).

**Only on the second PC behind the same router, after signing in?** Before 0.5.0 the game always reached the servers from port 3074, and some routers drop the second PC's connection when another already holds that port to the same server. 0.5.0 uses a port the system picks: update the launcher and press **Play**. (`FixedServerPort = true` under `[Networking]` in `uplay.toml` keeps 3074, for a router forwarded to it by hand.)

### The game freezes at the start (Linux, Steam Deck)

On a CPU with more than 16 threads, add the Steam launch option: [CPUs with more than 16 threads](Linux-and-Steam-Deck#cpus-with-more-than-16-threads).

### Play does nothing, or says "First, say whether the game may send its diagnostics"

Answer the diagnostics question first (it appears once, the first time you open 0.4.2 or later). Either answer is fine. See [Getting Started](Getting-Started#6-answer-the-diagnostics-question).

### Play says "requires elevation (os error 740)"

The game's `.exe` is set to **Run this program as an administrator** (its Properties › Compatibility), and launchers before 0.4.5 couldn't start it that way. 0.4.5 starts it as administrator itself, and Windows asks first. To stop that question, untick the setting on `Blacklist_DX11_game.exe` and `Blacklist_game.exe` (also under *Change settings for all users*).

### Play says "First, choose the new game options"

An update brought new game options: choose them in the **New game options** window (either way is fine). See [Launcher Settings › Game](Launcher-Settings#game).

### The game shows an "ERROR" box when it starts

| Message | Fix |
|---|---|
| *The server address is too long for the game* | Use the server's IP address, or a name of at most 27 characters |
| *Original library not found* / *uplay_r1_loader.orig.dll is invalid* | The game's original DLL is missing or wrong. Verify the game's files in Steam or Ubisoft Connect, then **Fix everything** |
| *Config couldn't be loaded* | `uplay.toml` in the game folder is damaged. Press **Fix everything**; the launcher keeps a damaged file as `uplay.toml.broken` and writes a new one |

### The game crashes

0.5.0 patches six crashes in the game's own code as the game starts (its files are never changed), on DirectX 9 and 11:
- destroying mercs' tagging devices with EMP or the overcharge suit;
- going back to the lobby after a match, most often after Play SvM;
- co-op, a minute or two after a mission ends;
- opening **Customize Gear**, or loading the hub;
- a player's navigation disrupted (a jammer, an EMP) while they hold no item;
- DirectX 11, when the game's window loses the focus or is covered while a video plays (seen on Intel graphics).

0.5.2 adds one more: on **Silo**, an hour or more into a session, when the game couldn't open part of the map it was loading in the background (DirectX 9 and 11). It now tries again on the next frames.

0.5.8 adds three more, on DirectX 9 and 11: a character hit by something the game had already lost track of, a noise reaching a computer-controlled character with nothing left controlling it, and the game asking what a player holds when they hold nothing. It also stops a crash in the game's audio as the game started (set off by 0.5.6's own audio fix as it went in), and a crash or hang now and then at the very end of quitting the game.

0.5.10 guards a co-op Extraction result row whose lookup finds nothing. It also fixes the game add-on's first code check, about two minutes into a DirectX 9 game: the check copied the game's whole 39 MB code section, which could exhaust the 32-bit process's address space and close the game with `0xC0000409`. It now compares 4 KiB fingerprints and reads the executable in pieces, finding the same 35 known cheat sites. An error while the overlay draws no longer closes the game, and a normal exit is no longer mistaken for a crash.

**With Fusion Fix installed, the game crashed a few seconds after it started** (0.5.0 to 0.5.3), started from **Play SvM**, **Play Co-op** or **Join**, or with the mouse turning beta on: Fusion Fix and 5th Echelon both change the same parts of the game, and Fusion Fix crashed when 5th Echelon's change went in first. From 0.5.4 Fusion Fix goes first, and both work with its default settings. FusionMod (`SplinterCellBlacklist.FusionMod.asi`, Fusion Fix's older releases) crashed the same way until 0.5.8, which treats it as Fusion Fix. On an older launcher, update it; or start with plain **Play**, or set `SkipIntro`, `SkipPressAnyKeyScreen` and `DisableNegativeMouseAcceleration` to 0 in `SplinterCellBlacklist.FusionFix.ini`.

Update the launcher and press **Play**. A crash that still happens is sent to the server's admins the next time the game starts, with where it happened ([Reporting a Problem › When the game crashes or freezes](Reporting-a-Problem#when-the-game-crashes-or-freezes)); a report of your own saying what you were doing helps most.

Should a crash fix ever be the problem itself: `DisableCrashFixes = true` in the game folder's `uplay.toml` (near the top, above the first line in square brackets, with the game closed) turns them all off, and `DisableUmdReadFix = true` only the lobby-return one.

### The game closes at once with 0xC0000142

Before 0.5.0, the game could close as it started when Windows couldn't read the version information of Ubisoft's `uplay_r1_loader.orig.dll`. 0.5.0 notes it in the log and starts. Update the launcher and press **Play** once.

### F5 does nothing in the game

- **On a laptop, or a keyboard without a function row:** the top row usually controls brightness or volume. Press <kbd>Fn</kbd>+<kbd>F5</kbd>, or turn on Fn Lock (often <kbd>Fn</kbd>+<kbd>Esc</kbd>) so the keys act as F1 to F12.
- **Keyboards with an F Lock key:** turn it on.
- **Or choose another key:** [Settings › Game](Launcher-Settings#game) › **In-game overlay, opened with** (F1 to F12, Insert, Home, End, Page Up or Down, Pause, Scroll Lock or <kbd>`</kbd>).
- **The game must be in front:** the key doesn't open the overlay while another window (a browser over a windowed game, say) has focus.
- **Still nothing:** check **In-game overlay, opened with** is on in [Settings › Game](Launcher-Settings#game), then restart the game. A notice in the corner when the game signs in (*Press F5 for friends, invites and match settings*) shows the overlay is running.
- **No notice at all, whatever key:** the overlay didn't start. On some PCs DirectX 11 refuses the small test device the overlay hooks in with; from 0.4.6 it's asked for in four ways, so update first. If it still doesn't come up, the game's log says why (*DirectX 11 wouldn't make the device the overlay hooks through*): [send a report](Reporting-a-Problem) while the game is running.

### The menus keep changing after the quick start (DirectX 9)

With the quick start on, the launcher takes the game through its menus into the lobby, and your keys and controller are held back while it does. On DirectX 9 its last step into the lobby can take a few seconds. Before 0.5.5, keys pressed in that time went through to the online menu afterwards: Enter there starts **Quick match**, and when nobody else is searching the game hosts a match, the next Enter leaves it, and it searches again, so the screens keep changing. From 0.5.5 your keys stay held until the quick start is in the lobby, and **Esc** stops it at once.

If it happens anyway, stop pressing for a moment: the game settles on the screen it's on. Then [report it](Reporting-a-Problem) straight away from the launcher, so the report carries that run's log.

### The overlay vanishes when I click in it (DirectX 9)

Before 0.4.5, on DirectX 9 a busy panel (a 4K screen, a high scale) could overrun the overlay's drawing buffer: it vanished while still open and holding your keys (<kbd>F5</kbd> or <kbd>Esc</kbd> closes it). 0.4.5 fixes it; on an older version, switch to DirectX 11 in [Settings › Game](Launcher-Settings#game).

---

## Signing in

### The overlay says "Couldn't sign in" or "Signed out by the server"

Quit the game, open the launcher and press **Fix everything**, then start the game again.

### The overlay says "Lost the 5th Echelon server"

The server stopped answering. Usually it's restarting for an update, and the game reconnects by itself within a minute or two. If it's down for booked maintenance, the launcher's notice under **Play** says when it's back, and offers a server that's up ([Maintenance](The-Launcher#maintenance)). If it lasts:
- check the server shows as online in the launcher's server menu;
- switch to another server if it doesn't;
- check your own internet connection.

On a busy server running 0.4.6, it could also come and go with **Couldn't load friends** and chat that never arrived: the server kept everyone's calls waiting behind chat. 0.4.7 fixed it, and servers update by themselves.

### The game can't go online, or the launcher says "Server not answering", only from your connection

On the community network everyone signs in to one server, in Canada, and on some providers' routes its answers get lost. From 0.5.5 the game notices and signs in through the relay near you from the next start, and the launcher does it at once when the server doesn't answer but the relay does. To do it every time: **Settings › Network › Always sign in through the relay near you**. See [Playing Over the Internet](Playing-Over-the-Internet#signing-in-through-the-relay-near-you).

From 0.5.8 the launcher tests its connection at each start and says what's in the way (a DNS that blocks the name, something answering in the server's place, a wrong PC clock, a provider cutting the connection): see [Error Messages](Error-Messages#when-the-launcher-cant-reach-the-network). 0.5.8 also fixes the game sometimes sitting at the start for a minute and then going on without online play when it signs in through a relay.

### "Update the launcher"

The server needs a newer version: press **Update**. See [Updates](Updates).

### The overlay says "The server refused this game"

The game's add-on is older than the server takes, usually because the game was started from Steam or Ubisoft Connect, which keep the old add-on. Quit the game and press **Play** in the launcher once: that updates it. To keep starting from Steam, turn on **Start the game through Steam** in [Settings › Game](Launcher-Settings#game). The game doesn't sign in again until it's restarted; see [When sign-ins are tried again](Error-Messages#when-sign-ins-are-tried-again).

### "Account refused", "Banned on this server" or "Couldn't check the account"

- **Account refused:** press **Connect** (or **Fix everything**); your identity signs you in again.
- **Banned on this server:** the check says for how long and why. Ask that server's admins, or play on another server.
- **Couldn't check the account:** the detail says why. *Too many failed logins; wait 10 minutes before trying again*: wait, then **Check again**. Forgot your password? The server's admins can reset it (on the community network, through the launcher's **Support** page).

---

## Joining and hosting

### A friend can't join me (or I can't join them)

Go through these in order:

1. **Same server?** You must be on the same server. Check the server card on both PCs. A friend on another server shows in the Squad tab on the launcher's Play screen, with **Join**.
2. **Same game data?** If the join fails with *"a different version of the game"* or *"data version mismatch"*, one of you has a mod or a changed game file. See [below](#different-version-of-the-game).
3. **Same launcher version?** Both press **Check for updates** in Settings › About.
4. **Is the host reachable?** On the **host's** PC, close the game and run the connection test. Look at **How players reach this PC**:
   - **Direct** or **Through the server's relay**: fine.
   - **Direct, router port opened …, but the server's packet still didn't arrive**: from 0.5.2 the server notices this by itself and relays the host. On an older release, set **Settings › Network › Internet play** to **Always through the server**, then try again.
   - **Windows Firewall** warns: press **Allow the game**.
5. **A VPN on?** A VPN that sends all traffic through it (NordVPN and the like) works but goes through the relay. Turn it off while you play if you can, and **Check again**.
6. **Two PCs on one home connection?** From 0.5.2 both play on the same relay: the second PC is told to forward another port, and if the router still lets nothing through, its game goes over HTTPS by itself. Turning on UPnP on the router helps either way.
7. **Joins keep failing with different hosts?** From 0.5.2 your games move to the relay for the rest of the session after two hosts in ten minutes (while others got in), and the overlay says so.
8. **Firewall software** other than Windows' own (in a security suite, say) may block the game's UDP traffic. Allow `Blacklist_DX11_game.exe` (or `Blacklist_game.exe`), or test with **Always through the server**.
9. **Try the other way round:** let the other player host.

From 0.5.4, joining a host on another relay works when the host plays directly (their router forwards the game's port): before, the joiner's relay dropped the game's first packets, and the joiner's game opened a lobby of its own instead. And a lobby nobody can get into on a quiet night goes through the relay after three players fail to join it.

From 0.5.5: if you fail twice to join a host others got into, your games go through the relay, and stay there for a week on that network; a router that forwards a different port from the one the game uses is checked and relayed if need be; and the game tells the server which player it couldn't reach, so that player goes through the relay. From 0.5.9 your game can reach players at every relay even when the launcher picked no relay for you, and if you play directly with no relay pings, one failed join into a player at another relay is enough to move you to the relay. See [Playing Over the Internet](Playing-Over-the-Internet#when-the-automatic-choice-is-wrong-052).

Still failing? Both of you send a report straight away (**Settings › Feedback › Send feedback**), and give the time with your time zone in the [issue](https://github.com/JDevWebb/5th-echelon-enhanced/issues/new/choose).

### The overlay says "Other players can't reach you"

The server isn't hearing from your game, so matches with other players won't connect. Usually a firewall or antivirus is blocking the game's traffic to the server: allow `Blacklist_DX11_game.exe` (or `Blacklist_game.exe`) in it. The banner says why, and goes away by itself once the server hears from the game again. If it lasts, restart the game. See [The In-Game Overlay](The-In-Game-Overlay#other-players-cant-reach-you).

### "Different version of the game"

Players whose game **data** differs can't join each other. It's almost always a mod: a loose `PEC.ini` in `src\SYSTEM` (the balaclava mod, say), or another changed file. The Status tab says **Your game data is modified** when it spots it.

- Steam and Ubisoft Connect copies, in any language, have the same data and play together.
- Players who all have the same mod play together fine.
- To play with everyone: remove the mod (or rename its file), or verify the game's files, then start the game again.
- The game doesn't always say it's the mod: sometimes a join just fails. From 0.4.5 (on the server) the overlay compares both games' data and says *Couldn't join: different game data*, and whose game has the mod.

### Find Teammate or Quick Match finds nobody

- Matchmaking only finds players **on the same server**. On the community network that's everyone (from 0.5.0); the launcher's **Matches** page shows what's open right now. Quiet hours are quiet: arrange a time with friends.
- Private matches are never offered to matchmaking, by design.
- For a game with a friend, use an invite instead.
- **Each mode is its own search:** the game only finds matches of the mode you picked (Blacklist, Classic, Team Deathmatch…). From 0.4.6 the overlay says when nobody hosts yours but someone hosts another: *Nobody is hosting &lt;mode&gt; right now*, and which mode is open.
- **Nobody joins the lobby you're hosting:** others find it when they search; wait a few minutes, or invite friends.
- **Every match is under way:** from 0.5.5 (on a 0.5.5 server) a match whose round has started is found and joined mid-round. Before, a round couldn't be joined once started, and from 0.5.2 the overlay said *the match is under way*. From 0.5.5 it says *isn't taking players* only when the host's game is turning joiners away for now.
- **Quick match keeps putting you in someone's lobby:** before 0.5.2, an invitation you hadn't accepted answered your searches for five minutes, even after **New match**. 0.5.2 drops waiting invitations when you ask for a new match or join a room.

### "Searching" never ends

Before 0.4.6, a search could be handed a match that was already being played. The host's game doesn't let anyone in mid-match, and the searching game waited on it for good. One match under way could block everyone searching its mode until it ended. With your server on 0.4.6, a match a join was just turned away from is left out of searches for a while, so a search finds an open match, or finds nothing and hosts a lobby the next player joins.

On an older server: close the game, then host a match yourself from the menu.

From 0.5.0 the host's game tells the server when its round has started, so searches skipped it from the start; from 0.5.5 searches find it again and you join mid-round (only a host turning joiners away is skipped). To avoid open matches altogether, start a new one of your own: [Matches](The-Launcher#matches).

### A lobby shows full, but a seat is empty

Before 0.5.9, a player who pressed Join on a match but whose game never got in stayed counted in it until they signed out, even while they played in another match (where they were listed too). The lobby read 8/8 with seven players, and the host's later lobbies after a host change carried them along. 0.5.9 takes them out. On an older server, raise **Most players** by one (<kbd>F5</kbd> › **Match**) to let the next player in.

### I want more (or fewer) players in a lobby

Press <kbd>F5</kbd> › **Match**, while you're in the lobby, before the match starts: **Players needed to start** and **Most players**. For example, co-op with more than two, or Spies vs Mercs with fewer than four. See [The In-Game Overlay](The-In-Game-Overlay#match).

---

## Friends and invites

### Invites don't arrive

- Both on the **same server**?
- On friends-only servers (all community servers), only **friends** can invite: add each other first.
- Invites last 30 seconds; send another.
- *"Couldn't invite …"*: the words after it say why (from 0.5.9): the server's answer didn't come, so try again; or it refused (too many invitations in a minute, wait a minute). Games before 0.5.9 always said *Host or join a match first*, which was rarely the reason.
- A block (either way) stops invites.

### I can't find my friend in Find players

You need to be on the same server to find each other. Agree on a server, then search again. Once you're friends, they follow you to every server of the network.

### A new friend doesn't show in the game's friend list

It updates by itself within a short while; if it doesn't, go back to the game's online menu, or restart the game.

### Someone has my friend's name, but isn't them

The overlay marks them **Not your friend &lt;name&gt; from &lt;server&gt;**: another player on a server outside your network. Don't accept invites from them thinking it's your friend.

---

## During a match

### Lag

- **Check your ping:** the overlay's **Server** tab (<kbd>F5</kbd>) shows your game's round trip to the server, e.g. *44 ms to the server*.
- **The host matters most:** on the community network your game already uses the relay nearest you; in **Matches**, pick a match whose host has a low ping to you.
- **A VPN on?** Turn it off while you play.
- **Relayed?** The overlay's **Server** tab says *Through the server's relay*. That adds a little delay. Turning UPnP on in your router's settings usually makes it direct.
- **Wi-Fi?** A cable helps.
- Remember that matches run between the players: the host's connection matters most. Let the player with the best connection host.

### Rubberbanding, hits not landing, or joins timing out in long sessions (0.4.6 and 0.4.7)

On 0.4.6 and 0.4.7, after the game had been running for a long time, a crash fix lost track of which of the game's packets had arrived: you jumped back for the other players, hits went late or not at all, hosts waited on joins that had come through, and the game's log grew huge, which made the game stutter too. 0.5.0 fixes it: update the launcher and press **Play**.

Still on 0.4.6 or 0.4.7? Until you can update, add `DisableCrashFixes = true` to `uplay.toml` in the game folder, near the top (above the first line in square brackets), with the game closed. It also turns off that release's other crash fixes, so take it out once you've updated.

### The game shows as "not responding" at a checkpoint or the start of a round

At co-op checkpoints and at the start of a Spies vs Mercs round the game waits, up to a minute, for every player's game, and before 0.5.8 it didn't answer its window meanwhile, so Windows showed it as "not responding". Leave it: it carries on when the wait is over. From 0.5.8 the window keeps answering during the wait; the close button and Alt+F4 take effect once it's over.

### Dropped from a match

- *Lost the 5th Echelon server* during play is usually a server restarting for an update; it reconnects by itself. The launcher's notice under the launch bar says when your server updates, or goes down for maintenance, and the overlay warns 10 minutes before maintenance.
- If it happens often, [send a report](Reporting-a-Problem) right after it happens.

---

## Saves and unlocks

### Co-op or Spies vs Mercs is locked

They need **rank 5**. Press **Raise to rank 5** (or **Set up a save**) in the Status tab, or **Settings › Save game › New rank 5 save…**. See [Save Games](Save-Games).

### The pre-order or DLC weapons, suits or missions are locked

From 0.5.8 the server hands every player the game's lost content (the pre-order, DLC and Uplay-reward packages: the tactical crossbow, USP45, G36C, MP5-10, ACS-12, PP-19, the Upper Echelon, 4E Eclipse and Raven suits, the suit lights, the exclusive skins, the Dead Coast and Billionaire's Yacht missions) and the 75-SP1 pistol, unlocked with the USP45. If they're locked, your server is older than 0.5.8 or has turned it off (`[content] unlock_lost`). What play gives (the early-access items, the black-market ARX160 and SA58, the Revenant suit) stays earned.

### My Ubisoft Connect progress didn't come over

The setup imports your Ubisoft Connect save only if you have no 5th Echelon save yet. Use **Settings › Save game › Import from Ubisoft Connect** (or **Import a save file…** and pick its `1.save`). Your current save is backed up first.

---

## Still stuck?

- [Error Messages](Error-Messages): look up the exact message.
- [Reporting a Problem](Reporting-a-Problem): send your logs and open an issue.
- The [Discords](Home#the-project), where other players can help.
