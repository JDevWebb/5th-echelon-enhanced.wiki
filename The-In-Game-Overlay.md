# The In-Game Overlay

Press <kbd>F5</kbd> in the game to open the 5th Echelon overlay; <kbd>F5</kbd> or <kbd>Esc</kbd> closes it. On most laptops and some keyboards the top row controls brightness or volume, so press <kbd>Fn</kbd>+<kbd>F5</kbd>, turn on Fn Lock (often <kbd>Fn</kbd>+<kbd>Esc</kbd>), or choose another key in [Settings › Game](Launcher-Settings#game). The key opens it only while the game is in front: switching to another window closes it and frees the mouse. While it's open it has its own mouse cursor, and the game gets no mouse or keys.

### With the keyboard or a controller

From 0.5.0 the overlay works without a mouse too:

| | Keyboard | Controller |
|---|---|---|
| Open and close | <kbd>F5</kbd> (<kbd>Esc</kbd> closes) | **View + Menu** together (Back + Start) |
| Move | Arrow keys, or <kbd>Tab</kbd> | D-pad or left stick |
| Press the button you're on | <kbd>Enter</kbd> or <kbd>Space</kbd> | **A** |
| Back | <kbd>Esc</kbd> closes | **B** closes a menu or question, then the overlay |
| Next or previous tab | | **RB** / **LB** |

A green ring shows where you are. From the list of tabs, <kbd>→</kbd> (or right on the d-pad) goes into the tab's page. While the overlay is open the game sees the controller at rest, so you don't move or shoot behind it. On a Steam Deck the controller works as an Xbox controller; type in Chat or Find players with the Deck's keyboard (**Steam + X**).

The header shows the version, and on the right **Connected · relay &lt;ping&gt; ms · &lt;your name&gt;**, or **Not connected**. The ping is your game's round trip to its relay; until the relay has answered it shows **server &lt;time&gt; ms**, the server's response time, instead. On a narrow screen your name is left out.

The overlay is drawn at your screen's own size, so its text stays sharp below 1080p too. It's on by default; turn it off, or choose its key, in [Settings › Game](Launcher-Settings#game) (**In-game overlay, opened with**).

## When the game starts

A notice in the corner says **Signed in as &lt;you&gt;** and how many friends are online, with *Press [F5] for friends, invites and match settings*. With Internet play set to **LAN or VPN only** ([Settings › Network](Launcher-Settings#internet-play)), it adds *Internet play is set to LAN or VPN only: players elsewhere can't join you.* If it says something else, see [the error banners](#error-banners) below.

## The tabs

Six tabs: **Friends**, **Find players**, **Chat** (on the community network), **Invites**, **Match** and **Server**. Friends, Chat and Invites show a count when something's waiting, and the overlay opens on Friends or Invites when it is.

### Friends

- **Want to be your friend:** friend requests for you, with **Accept**, **Decline** and **Block**.
- **Your friends:** with what they're doing ("Online, in the menus", "Spies vs Mercs · in a match with …", "Offline"), and **Invite** (when they're online), **Join** (when they're in a party or public match you can join: [Joining a friend](Friends-and-Invites#joining-a-friend)), **Remove** and **Block**.
- **On other servers:** friends playing on another server of your network. To play together, one of you joins the other's server: the Squad tab on the launcher's Play screen has a **Join** button for it.
- **Waiting for an answer:** requests you sent, with **Cancel**.
- **Blocked:** who you've blocked, with **Unblock**.

From 0.5.0, **Remove** and **Block** ask first, saying what they do.

The note at the top says who can invite you on this server: everyone, or only friends (the server decides; community servers are friends-only).

### Find players

Search by part of a name, or leave the box empty and press **Search** for everyone online. Each player has **Add friend**, **Block** or **Invite**. Each shows their identity (e.g. `ID K7QF-2M9D (name reserved)`), or *no identity*.

**"Not your friend Kiwi from play.example.org"** means someone has a friend's name but isn't them: a different player using the same name on a server outside your network.

### Chat

Global, Lobby and Messages with your friends, with a box to type in; right-click a name to add them, block them, report the message or delete your own. Each line shows when it was sent. New messages pop up at the top right as [Settings › Notifications](Launcher-Settings#notifications) says. All about it: [Chat](Chat).

### Invites

Invites waiting for you, each with a countdown (they last 30 seconds), **Accept** and **Decline**. **Accepting takes you straight into their match.**

Invites also pop up in the corner of the screen: press <kbd>F5</kbd> to accept or decline. With **Join invites automatically** on (Settings › Game), you join as soon as one arrives.

### Match

Change the lobby you're in, before the match starts:
- **Players needed to start:** the match waits for this many players.
- **Most players:** the most allowed in the lobby (Spies vs Mercs classic is 2 against 2, co-op is 2).

Above the mode's own size (2 for co-op, 4 for Classic, 6 for Frontline, 8 for Blacklist, Team Deathmatch and Capture), it says in amber *More than &lt;n&gt; players can crash or freeze the game for some players in this mode*. It's still allowed: plenty of big lobbies play fine, but most of the crashes and freezes in reports come from them. A Spies vs Mercs map has 5 starting spots a team, so a sixth player on a team starts elsewhere. (From 0.4.6, on a 0.4.6 server.)

For example, co-op with more than two players, or Spies vs Mercs with fewer than four. Outside a lobby it says *Host or join a lobby to change these.*

#### Choose your match

From 0.5.0, on a 0.5.0 server, in or out of a lobby:
- **Start a new match** with **New match**: quick match then skips every open match and you host your own. **Cancel** takes it back.
- Below it, the open public matches on your server, each with **Join**. From 0.5.5 one marked *Under way* is joined mid-round (before, once it was over); *Full* has no seat left.

The launcher's Matches tab shows the same in full, with who's in each match: [The Launcher › Matches](The-Launcher#matches).

#### Report a player

From 0.5.0, on a 0.5.0 server: who's in your match, and who was in your matches of the last 30 minutes, each with **Report**. Choose why (**Cheating**, **Griefing**, **Their name** or **Something else**), say what happened if you like, and **Send report**. The admins get it with the match and the server's log of it. Reports are for the admins only: the player isn't told who reported them. A player you've reported shows *Reported: the admins have it*.

From 0.5.9, on a 0.5.9 server, each player in your match also shows your estimated ping to them, e.g. *In your match · ping about 85 ms*. So does a friend on the Friends tab when they're in your match or party. It's worked out, not measured: your game's round trip to its relay, plus theirs to their relay, plus the round trip between the two relays when they're on different ones. It shows only when your traffic to that player goes through the relays and every part is known. If you're both connected directly, or one of you is direct and the other is relayed elsewhere, the path doesn't go through the relays the same way, so no ping is shown.

### Server

| Row | Shows |
|---|---|
| **Address** | The server you're on, and whether it answers |
| **Server** | Its version |
| **Server response time** | How long the server takes to answer the overlay, its own work included: not a ping |
| **Ping to your relay** | Your game's own round trip to its relay (the server's own helper on a server without relays), measured every 20 seconds |
| **Other players reach you** | How other games reach yours (below), and the same ping, e.g. *· 44 ms to the relay* |
| **Signed in as** | Your name there |
| **Your identity** | Your identity's short id |
| **Game add-on** | The client's version |

**Other players reach you** says how you're connected for matches:

| It says | Meaning |
|---|---|
| **Direct, router port opened** | Your router forwards the game's port: the best case |
| **Direct, local network** | Players on your own network reach you directly |
| **Through the server's relay** | Your router can't be reached from outside, so your matches go through the server. Works fine, with a little more delay |
| **Through the relay (…), over HTTPS (slower than usual)** | Your network blocks the game's traffic (or you chose **Always go through HTTPS**), so it goes through the server over HTTPS. See [Playing Over the Internet](Playing-Over-the-Internet#where-the-games-traffic-is-blocked-https) |
| **Direct, no router port open … others may not be able to join you** | Nothing forwards the port, and the relay isn't in use. If friends can't join you, set Internet play to **Always through the server** ([Settings › Network](Launcher-Settings#internet-play)) |
| **Local address only (NAT traversal is off)** | Internet play is set to **LAN or VPN only** |
| **Asking the server for this PC's public address...** | Still finding out; it settles in a few seconds |

**Ping to your relay** is your game's own round trip, so it's the number to quote when you report lag.

**Sign in again** signs the game in to the server again, e.g. after the server restarted. It usually does this by itself.

More on how this works: [Playing Over the Internet](Playing-Over-the-Internet).

## Notices

Short notices appear at the bottom of the screen for a few seconds:
- *&lt;name&gt; wants to be friends. Press F5 to answer.*
- *&lt;name&gt; accepted your friend request.*
- *Invite sent to &lt;name&gt;*, or *Couldn't invite &lt;name&gt;.* with the reason: *The server's answer didn't come; try again.*, the server's own refusal (*Too many invitations; try again in a minute*), or, before 0.5.9, always *Host or join a match first, then try again.*
- *Your network changed* (0.5.9): this PC moved to another network (Wi-Fi, a hotspot or a VPN), so a match you were in was lost. Host or join again; if others can't reach you, restart the game so the launcher picks the new network.
- *Blocked &lt;name&gt;. They can't see you or invite you.*

A card above them says what just went wrong, and why, for 15 seconds:
- **Couldn't join: …**: a full lobby, a locked or closed one, or different game data (and whose game has the mod).
- **The match isn't taking players** (0.5.5; before, *The match is under way*): your search found nothing because every open match's host is turning joiners away for now. Try again in a few minutes, or host and wait for others. A match whose round has started is found and joined mid-round from 0.5.5.
- **Nobody is hosting &lt;mode&gt; right now**: your search found nothing, but matches of another Spies vs Mercs mode are open; the game only finds the mode you search for. Pick that mode, or host yours and wait.
- **Your games now go through the server**: a join didn't work (or other players' games couldn't reach yours), so your games go through the relay, sometimes for a week on that network. If it keeps happening, choose **Always through the server** in the launcher's **Settings › Network**. See [Playing Over the Internet](Playing-Over-the-Internet#when-the-automatic-choice-is-wrong-052).
- **The host migration didn't finish**: the host left and nobody could take over within 15 seconds, so you've left the match (the game would otherwise wait on *Host has changed. Migrating match...* for ever).

### Before maintenance

From 10 minutes before your server (or the whole network) goes down for booked maintenance, a notice in the corner says how long is left, for how long, and the admins' note:
- **Server maintenance in &lt;n&gt; min**: *This server goes down for about 1 hour … Finish your match before then.*
- **Closing for maintenance in &lt;n&gt; min**: *Only testers can play for about 1 hour … You'll be signed out when it starts.* Once it has, the overlay says **Closed for maintenance**, until when.
- **Network maintenance in &lt;n&gt; min**: *Friends and invites pause for about 1 hour … Your match carries on.*

The launcher warns earlier, under **Play**: see [The Launcher › Maintenance](The-Launcher#maintenance).

### Notices from the admins

A notice the admins post to every player (**Known issue**, **Fixed** or **News**) shows once in the corner for 20 seconds if you're in the game when it's posted or changed. The launcher shows it above **Play** too.

## Other players can't reach you

An amber banner at the top centre, **Other players can't reach you**, means the server's NAT helper isn't hearing from your game, so matches with other players won't connect. It says why, and goes away by itself once the server hears from the game again:

| It says | What to do |
|---|---|
| *The server hasn't heard from the game (for &lt;n&gt; s) … A firewall or antivirus may be blocking the game's UDP traffic to the server (port &lt;p&gt;).* | Allow `Blacklist_DX11_game.exe` (or `Blacklist_game.exe`) in your firewall or antivirus. If it lasts, restart the game |
| *Windows won't let the game send to the server (UDP port &lt;p&gt;) … Allow the game in your firewall or antivirus.* | Allow the game in your firewall or antivirus |
| *The server's NAT helper can't be found … Check this PC's internet connection.* | Check your internet connection |
| *The server hasn't registered this game yet … If it lasts, restart the game.* | Wait a moment; if it lasts, restart the game |

More: [Playing Over the Internet](Playing-Over-the-Internet).

## Error banners

A banner at the top centre means the game isn't connected to 5th Echelon properly:

| Banner | What to do |
|---|---|
| **5th Echelon isn't set up**: *No server is set for the game.* | Open the launcher and press **Connect** on a server |
| **Couldn't sign in to the server**: *Your account or password was refused.* | Quit the game, open the launcher, and press **Fix everything** |
| **Signed out by the server**: *Signing in again didn't work.* | Same: quit, then **Fix everything** in the launcher |
| **Lost the 5th Echelon server**: *Reconnecting now. Invites are paused until it's back.* | Wait a minute: it reconnects by itself (servers restart briefly when they update). If it lasts, check the server is online in the launcher, and switch servers if it isn't |
| **The server refused this game**: *This server needs 5th Echelon &lt;version&gt; or newer … Start the game with Play in the 5th Echelon launcher to update it* | Quit and press **Play** in the launcher once, which updates the game's add-on. Started from Steam or Ubisoft Connect, the game keeps its old add-on. With a current launcher running, it says so: *this game was started without it*. To keep starting from Steam, turn on **Start the game through Steam** in [Settings › Game](Launcher-Settings#game). The game doesn't try to sign in again until it's restarted |
| **Waiting to sign in again**: *The server had too many sign-ins from this game* | Wait a few minutes: it tries again by itself |
| **The game was started offline**: *It was started with -offline …* | Remove `-offline` from the game's launch options in Steam (the game's Properties › General), and start the game again |
