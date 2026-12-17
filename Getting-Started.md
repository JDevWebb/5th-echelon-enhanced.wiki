# Getting Started

From nothing to a match in about five minutes. The launcher does the setup: it finds the game, installs the 5th Echelon client, makes your account and your save, and tells you if anything is wrong.

## What you need

- **Splinter Cell: Blacklist on PC**, from Steam or Ubisoft Connect. Any language: Steam and Ubisoft Connect copies play together.
- **Windows 10 or 11.** On Linux or a Steam Deck, follow [Linux and Steam Deck](Linux-and-Steam-Deck) instead.
- **No VPN and no port forwarding.** If you have Radmin VPN, Hamachi or similar installed, you can leave it installed.

Used the original 5th Echelon launcher before? Read [Coming from 5th Echelon](Coming-from-5th-Echelon) first; it's quick.

## 1. Download the launcher

Download **`launcher.exe`** from the [latest release](https://github.com/JDevWebb/5th-echelon-enhanced/releases/latest). It's a single file with nothing to install: put it anywhere you like, e.g. a folder on your desktop or `C:\Games\5th-Echelon`.

> **Tip:** Windows or your antivirus may warn about it, because it's new and not code-signed yet, and because it installs a DLL into the game. That's a false positive. [Antivirus Warnings](Antivirus-Warnings) shows how to check your download is genuine and how to restore it.

## 2. Run it: it finds the game

The launcher looks in your Steam libraries, Ubisoft Connect, and the usual folders on every drive. Usually you go straight to step 2 with **Splinter Cell: Blacklist found**.

If it can't find the game, it says *"It wasn't in Steam, Ubisoft Connect or the usual folders. Choose the folder you installed it to."* Press **Choose folder…** and pick the folder that contains `Blacklist_game.exe` or `Blacklist_DX11_game.exe` (usually `…\Splinter Cell Blacklist\src\SYSTEM`). It remembers it.

## 3. Choose a server

<p align="center"><img src="images/setup-server.png" width="720" alt="Step 2 of 5, Choose a server: the game found, the 5th Echelon Community server (Beauharnois, Canada) chosen and marked Best for you, an address box, Ping again and Find on my network"></p>

The [community server](Servers-and-Networks#the-community-network) is already picked for you: everyone plays on it, and your game uses the relay nearest you by itself. On a network of several servers the launcher pings each and picks the closest, marked **Best for you**. Ping is how long a message takes to reach the server and back: lower is better.

- **Usually:** leave the pick as it is.
- **Your group has its own server or network?** Type its address in **Or a server's address** instead.
- **At a LAN party?** Press **Find on my network**.

Then press **Connect**. Connecting:
1. installs the 5th Echelon client into the game, keeping the game's own file so you can [undo it](Files-and-Folders#undoing-the-install) any time;
2. checks the server answers;
3. makes your [identity](Your-Account-and-Identity), the key that signs you in from now on;
4. finds your account, or asks for a name (next step);
5. brings over your Ubisoft Connect save, or makes a rank 5 one, so co-op and Spies vs Mercs are unlocked.

The bar along the bottom of the window shows each step as it happens. If something fails, it stays there with **Try again** and **Copy details**.

## 4. Pick your name

<p align="center"><img src="images/setup-name.png" width="720" alt="Step 3 of 5, Pick your name: You don't have an account on scbl.jdevwebb.net yet; a Your name box and a Create account button"></p>

Choose the name other players will see and press **Create account**. You never need a password: your identity signs you in, on this server and on every other server of the network, with the same name.

- Names can use the letters A–Z, digits, `_`, `-` and `.` (spaces become `_`), up to 32 characters.
- Names are unique whatever their case: "Kiwi" and "kiwi" are the same name.
- Some names are reserved (admin, moderator, server, ubisoft and the like).

## 5. Choose your game options

Once your account is made, the setup lists the options that change how the game plays, with what we recommend already chosen:

- **Mouse moves 1:1** (recommended): no negative mouse acceleration, so fast flicks turn as far as slow ones.
- **Brighten the picture** (off): a brighter picture, for a game that looks too dark.
- **No automatic climbing** (off): Sam climbs and vaults only when you tell him to.
- **Holographic sight fix (Spies vs Mercs mercs)** (off, from 0.5.9): the holographic sight and the red dot swap sight models.
- **Quick-drop EMP on the whistle key (Spies vs Mercs Classic)** (off, from 0.5.9): one press of the whistle key drops a Classic spy's EMP (not the Blacklist rules' EMP grenade); your key bindings stay as they are.
- **Mouse turning the same at any frame rate** (recommended, from 0.5.10): above 60 fps the game turns less for the same mouse movement; this scales the mouse's turn to match 60 fps. Controllers are left alone.
- **No camera shake** (off, from 0.5.10): the camera no longer shakes from explosions, hits and the like. Only your view changes.
- **Wider field of view** (off, from 0.5.10): you see 10 degrees more to each side than the game's own view. Only your view changes.
- **Fix slow Spy turns at high FPS** (off, from 0.5.10; written by Avraham33333): above 60 FPS, restores normal turning while moving upright, crouching or sprinting with a keyboard or controller, in the campaign, co-op and as a Spy in every Spies vs Mercs mode.

Tick or untick any, then **Continue**. Change them any time in [Settings › Game](Launcher-Settings#game).

## 6. Answer the diagnostics question

The first time, the launcher asks whether the game may send the server a short diagnostic log while you play. It helps the server's admins see why a join failed on your side.

<p align="center"><img src="images/diagnostics-prompt.png" width="720" alt="Help us fix connection problems: what's sent, what's removed first, and the buttons Show me an example, Keep sending and Turn it off"></p>

- **Show me an example** shows the lines your last game would have sent.
- **Keep sending** or **Turn it off**: either is fine, and Play waits until you've chosen. Nothing is sent before you answer.
- Your PC's name, your Windows account name, your user folder and your internet address are removed before anything leaves your PC. Change it any time in [Settings › Feedback](Launcher-Settings#feedback).

## 7. Press Play

<p align="center"><img src="images/play-ready.png" width="720" alt="The Play screen: the server card, and the Play button with Ready to play, everything checked"></p>

When **Play** says **Ready to play** under its name, press it. A note (amber) never stops you; a problem (red) is explained in the **Status** tab with a button that fixes it, and the Play button offers the fix too. See [Status Checks](Status-Checks).

## 8. In the game

- Go online from the game's menus as usual: **Find Teammate** and **Quick Match** for matchmaking, or a lobby for friends.
- Press <kbd>F5</kbd> (<kbd>Fn</kbd>+<kbd>F5</kbd> on most laptops) for the [overlay](The-In-Game-Overlay): add friends, see who's online, answer invites, set the lobby's player limits, choose your match and report a player.
- To play with a friend, add each other as friends in the overlay or the launcher's **Friends** screen (**Find players**, then **Add friend**), then invite them from the overlay or the game's friend list. See [Friends and Invites](Friends-and-Invites).

## Next

- Something red on the Play screen? → [Status Checks](Status-Checks)
- A join that doesn't work? → [Troubleshooting](Troubleshooting)
- New PC later? Copy your identity first → [Moving to another PC](Your-Account-and-Identity#moving-to-another-pc)
