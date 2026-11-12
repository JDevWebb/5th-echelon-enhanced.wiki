# Chat

From 0.4.6, the community network has text chat, in the launcher and in the game's overlay. It's separate from the game's own chat: Global reaches everyone on the network, and messages reach your friends, from the launcher as well as in the game. It's on the community network only: a server or network of your own has everything else, but not chat.

## Rooms

| Room | Who's in it | Kept for |
|---|---|---|
| **Global** | everyone on the community network, on every server | 7 days |
| **Lobby** | the players in your party or match | 2 hours |
| **Messages** | you and one friend, whatever server each of you is on | 30 days |

- **Global** needs your account to be linked to your identity (the launcher does that when you connect), and a new account can post there after 30 minutes signed in, or a match.
- **Messages** are between friends only. Add someone as a friend first ([Friends and Invites](Friends-and-Invites)).
- **Lobby** shows while you're in a party or a match.

## In the launcher

The **Chat** page on the left (from 0.5.0, Comms): the rooms across the top as frequencies, **// Global** with how many are on, **// Lobby** while you're in one, then each friend you're writing to with their unread, and **+ Message** to start one. A sender's lines sit together under their name, with a line for each day and one where the messages you haven't seen start. **Lobby** says who joined and left, and tags a line typed in the game **IN GAME**. Beside Global, the **Roster** lists who's on (behind a Roster button in a narrower window). The side menu shows a dot for direct messages and mentions you haven't seen, and the taskbar flashes for them when the launcher is behind other windows.

## In the game

Press <kbd>F5</kbd> (or your overlay key) › **Chat**: the same rooms, with a box to type in. The tab counts direct messages and mentions you haven't seen.

New messages pop up at the top right as [Settings › Notifications](Launcher-Settings#notifications) says, for each room: **Never**, **Only mentions**, **Outside matches** or **Always**. Unless you change it, Global pops up outside matches, and Lobby and your friends always. Several messages close together show as one ("3 new messages").

### The game's own chat in a match

The game has its own chat in a match too, on every server: <kbd>Y</kbd> for everyone, <kbd>T</kbd> for your team (Options › Controls changes them). The game sends a player's lines only to the host, and before 0.5.0 the host showed them but passed them on to nobody: with three or more players, only the host read anyone else's. From 0.5.0 the host's game passes each line on, team chat to the team only (thanks to mpw). Only the host needs 0.5.0. `ChatRelay = false` near the top of `uplay.toml` (above the first line in square brackets) turns it off.

This chat stays inside the match: it isn't kept, and the rooms above, their rules and their reporting don't apply to it.

## On a message

In the launcher, point at a line (or move to it with the keyboard) and its actions show as words; in the overlay, right-click the name:
- **Add friend**, **Invite**, **Block**, or for a friend **Message**. Blocking takes their messages away at once.
- **Report** the message, with a reason: the network's admins see it, and what came before it.
- **Delete** a message of your own: it goes for everyone.

Type **@name** to mention someone: it's highlighted for them, and counts for **Only mentions**.

To invite someone into your match, use **Online now** in the Squad tab on the launcher's Play screen, or the overlay's **Find players**.

## The rules

- **No links**, except a Discord invite on its own (`discord.gg/…`): in Global, one every 10 minutes. The launcher asks before opening one, and says while you type when a link won't be sent.
- **Slurs and hate are masked** (`***`). Swearing is fine.
- **Not too fast:** 5 messages in 10 seconds, 30 a minute, and not the same message twice within 30 seconds.
- **Messages are kept** for the times above, and **the network's admins can read them.** They act on reports: deleting a message, muting someone in a room or everywhere (for a time or for good), or a ban. Nothing is muted automatically. A muted player is told when they try to post.
- **Blocking** someone hides their messages from you everywhere, and stops their messages to you.

## Messages the box won't send

| It says | Why |
|---|---|
| *That message wasn't sent: links aren't allowed in chat (a Discord invite is).* | Take the link out (a Discord invite on its own is fine) |
| *New accounts can post in Global after 30 minutes signed in, or a match: &lt;n&gt; more minutes.* | Play a while first; Lobby and Messages work straight away |
| *Slow down: try again in &lt;n&gt; s.* | Too many messages in a short time |
| *You just sent that.* | The same message again within 30 seconds |
| *You've been muted.* (or *for &lt;n&gt; more minutes*) | The admins muted you, in that room or everywhere |
| *Chat isn't open on this server.* | Your server isn't on the community network, or it's still starting |

More, for those who run servers: [Chat](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/chat.md) in the docs.
