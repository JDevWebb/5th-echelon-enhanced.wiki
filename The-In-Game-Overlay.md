# The In-Game Overlay

Press <kbd>F5</kbd> in the game to open the 5th Echelon overlay; <kbd>F5</kbd> or <kbd>Esc</kbd> closes it. While it's open it has its own mouse cursor, and the game gets no mouse or keys.

The header shows the version, and on the right **Connected · &lt;ping&gt; ms · &lt;server&gt;**, or **Not connected**.

The overlay is on by default; turn it off in [Settings › Game](Launcher-Settings#game) (**In-game overlay (F5)**).

## When the game starts

A notice in the corner says **Signed in as &lt;you&gt;** and how many friends are online, with *Press [F5] for friends, invites and match settings*. If it says something else, see [the error banners](#error-banners) below.

## The tabs

Five tabs: **Friends**, **Find players**, **Invites**, **Match** and **Server**. Friends and Invites show a count when something's waiting, and the overlay opens on them when it is.

### Friends

- **Want to be your friend:** friend requests for you, with **Accept**, **Decline** and **Block**.
- **Your friends:** with what they're doing ("Online, in the menus", "Spies vs Mercs · in a match with …", "Offline"), and **Invite** (when they're online), **Remove** and **Block**.
- **On other servers:** friends playing on another server of your network. To play together, one of you joins the other's server: the launcher's Friends card has a **Join** button for it.
- **Waiting for an answer:** requests you sent, with **Cancel**.
- **Blocked:** who you've blocked, with **Unblock**.

The note at the top says who can invite you on this server: everyone, or only friends (the server decides; community servers are friends-only).

### Find players

Search by part of a name, or leave the box empty and press **Search** for everyone online. Each player has **Add friend**, **Block** or **Invite**. Each shows their identity (e.g. `ID K7QF-2M9D (name reserved)`), or *no identity*.

**"Not your friend Kiwi from play.example.org"** means someone has a friend's name but isn't them: a different player using the same name on a server outside your network.

### Invites

Invites waiting for you, each with a countdown (they last 30 seconds), **Accept** and **Decline**. **Accepting takes you straight into their match.**

Invites also pop up in the corner of the screen: press <kbd>F5</kbd> to accept or decline. With **Join invites automatically** on (Settings › Game), you join as soon as one arrives.

### Match

Change the lobby you're in, before the match starts:
- **Players needed to start:** the match waits for this many players.
- **Most players:** the most allowed in the lobby (Spies vs Mercs classic is 2 against 2, co-op is 2).

For example, co-op with more than two players, or Spies vs Mercs with fewer than four. Outside a lobby it says *Host or join a lobby to change these.*

### Server

| Row | Shows |
|---|---|
| **Address** | The server you're on |
| **Signed in as** | Your name there |
| **Response time** | Your ping to it |
| **Server** | Its version |
| **Other players reach you** | How other games reach yours (below), and your ping to the server, e.g. *· 44 ms to the server*, measured every 20 seconds |
| **Your identity** | Your identity's short id |
| **Game add-on** | The client's version |

**Other players reach you** says how you're connected for matches:

| It says | Meaning |
|---|---|
| **Direct, router port opened** | Your router forwards the game's port: the best case |
| **Direct, local network** | Players on your own network reach you directly |
| **Through the server's relay** | Your router can't be reached from outside, so your matches go through the server. Works fine, with a little more delay |
| **Direct, no router port open … others may not be able to join you** | Nothing forwards the port, and the relay isn't in use. If friends can't join you, set Internet play to **Always through the server** ([Settings › Network](Launcher-Settings#internet-play)) |
| **Local address only (NAT traversal is off)** | Internet play is set to **LAN or VPN only** |
| **Asking the server for this PC's public address...** | Still finding out; it settles in a few seconds |

The ping is your game's own round trip to the server, so it's the number to quote when you report lag.

**Sign in again** signs the game in to the server again, e.g. after the server restarted. It usually does this by itself.

More on how this works: [Playing Over the Internet](Playing-Over-the-Internet).

## Notices

Short notices appear at the bottom of the screen for a few seconds:
- *&lt;name&gt; wants to be friends. Press F5 to answer.*
- *&lt;name&gt; accepted your friend request.*
- *Invite sent to &lt;name&gt;*, or *Couldn't invite &lt;name&gt;. Host or join a match first, then try again.*
- *Blocked &lt;name&gt;. They can't see you or invite you.*

## Error banners

A banner at the top centre means the game isn't connected to 5th Echelon properly:

| Banner | What to do |
|---|---|
| **5th Echelon isn't set up**: *No server is set for the game.* | Open the launcher and press **Connect** on a server |
| **Couldn't sign in to the server**: *Your account or password was refused.* | Quit the game, open the launcher, and press **Fix everything** |
| **Signed out by the server**: *Signing in again didn't work.* | Same: quit, then **Fix everything** in the launcher |
| **Lost the 5th Echelon server**: *Reconnecting now. Invites are paused until it's back.* | Wait a minute: it reconnects by itself (servers restart briefly when they update). If it lasts, check the server is online in the launcher, and switch servers if it isn't |
