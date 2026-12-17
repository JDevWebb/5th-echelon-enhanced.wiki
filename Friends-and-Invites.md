# Friends and Invites

5th Echelon Enhanced has real friend lists: you add friends, they accept, and you can block people. Your friends follow you to every server of your network.

From 0.5.0 the launcher's **Friends** screen has it all in one place, as the overlay does in the game: your friends, requests both ways, finding players, and who you've blocked ([The Launcher › Friends](The-Launcher#friends)).

## Adding a friend

1. In the game, press <kbd>F5</kbd> and open **Find players**; or, in the launcher, open **Friends › Find players**.
2. Type part of their name and press **Search** (in the overlay, leave it empty to see everyone online; the launcher shows who's online before you type).
3. Press **Add friend**.
4. They get a notice (*&lt;you&gt; wants to be friends. Press F5 to answer.*) and accept it in the overlay's **Friends** tab, or in the launcher's **Friends › Requests**.

You both need to be on the **same server** to find each other in **Find players**. Once you're friends, it doesn't matter: friends follow you between the servers of a network.

New friends show in the game's own friend list without restarting the game. Your friends see you online as soon as you're signed in.

If your game drops or you restart it, friends see only the lobby your game is in now: lobbies the old game made or joined are cleaned up when the server lets its old connection go. From 0.5.0 a game started again is let in straight away, instead of waiting up to a minute for that.

## Inviting a friend into your match

1. Host a lobby or a private match in the game, as usual.
2. Invite your friend: from the overlay (**Friends › Invite**) or from the game's own friend list.
3. They get a notice in the corner, press <kbd>F5</kbd> and **Accept** (within 30 seconds), and go straight into your match.

Private matches (co-op and Spies vs Mercs) stay private: only invited players get in, and they're never offered to strangers through **Find Teammate** or **Quick Match**.

> **Tip:** **Join invites automatically** (Settings › Game) accepts invites as soon as they arrive.

**In a party?** From 0.5.0, a party leader who accepts an invitation into a friend's private match keeps the party: the members who are the host's friends come along, and the others still need the host's own invitation. After the match the party comes back together.

### "Couldn't invite &lt;name&gt;"

*Couldn't invite &lt;name&gt;.* is followed by why (from 0.5.9): the server's answer didn't come (try again), or it refused (*Too many invitations; try again in a minute*: about 20 a minute are taken).

### Invites that never arrive

- Are you on the **same server**? Matches, parties and invites stay on one server. A friend on another server of the network shows under **On other servers** in the overlay, and in the Squad tab on the launcher's Play screen with **Join**: one of you switches to the other's server.
- On friends-only servers (all community servers), only **friends** can invite you. Add each other first.
- An invite lasts 30 seconds. Send another.
- Has one of you blocked the other? Blocks stop invites both ways.

More in [Troubleshooting](Troubleshooting#invites-dont-arrive).

## Joining a friend

From 0.4.6, **Join** beside a friend takes you into their game without waiting for an invite. It's in the overlay (**Friends** and **Find players**) and in the launcher (the **Squad** tab on Play, and the **Friends** screen), and the launcher starts the game first if it isn't running.

- **Where it takes you:** your friend's party, or the public match they're in (a quick match or a public lobby), whoever hosts it.
- **Private matches still need an invite**, a friend's too, and so does a party its host made invite-only. Join isn't offered there: the host chose who comes in.
- **A match that has started** can't be joined until it's over: the host's game turns joiners away mid-match. Once someone has been turned away, Join isn't offered there for a while, and the launcher says the match has started.
- **Through a friend in someone else's game:** in a public match, always; in a party, only when its host is that friend's friend too.
- **No server can pull you anywhere:** your game takes this kind of invite without a click only for the friend you pressed Join on, in the last 5 minutes, once. Any other invite waits for your click (or auto-join, if you turned it on).
- Your server needs 0.4.6. On an older one, Join isn't shown.

## Who can invite you

Each server decides who is on the game's friend list:

| The server's mode | The game's friend list | Who can invite you |
|---|---|---|
| **Friends only** (all community servers) | Only your friends | Only your friends |
| **Everyone** (a server's default, unless its operator chose friends only; the Linux installer chooses friends only) | Every player on the server | Anyone you haven't blocked |

The launcher marks friends-only servers with a **Friends only** badge.

## Blocking

**Block** (in Friends, Find players or a friend request, in the overlay or the launcher) asks first, then does all of this:
- ends any friendship or request between you, and removes their invites and notices;
- hides each of you from the other: friend lists, searches, and who's online;
- stops invites and messages either way;
- from 0.5.0, makes quick match leave out matches they're in.

They aren't told. Their friend requests look sent, but never arrive. In the launcher, **Undo** takes a block back straight after. **Unblock** in the overlay's **Blocked** list, or in the launcher's **Friends › Blocked**. A block of a player with an identity holds on every server of your network, when you have an identity too.

Someone cheating, griefing or with a bad name? Block them, and tell the admins with **Report** in the overlay's [Match tab](The-In-Game-Overlay#report-a-player).

## Friends on other servers

A network's servers share friendships and blocks: be friends on one, and you're friends on all of them, with the same names. But matches stay on one server, so to play together you need to be on the same one:

- **In the launcher**, the **Squad** tab on Play lists each friend playing elsewhere as *On &lt;server&gt;* with **Join**. It asks first, then moves you to their server, signed in with your identity. Quit the game first. The **Friends** screen lists them under **Playing on other servers**, with **Switch server**, which does the same.
- **In the overlay**, the Friends tab lists them under **On other servers**.

It can take about a minute and a half for a friend to show up on another server after they start playing.

Only friends see where you play, never someone you've blocked.

## Names that look like a friend's

Within a network, each name belongs to one player. But on a server **outside** your network, someone else can have your friend's name. The overlay remembers your friends' identities from every server, and warns you: **Not your friend &lt;name&gt; from &lt;server&gt;**, in search results, friend requests and invites.

## Limits

To keep public servers free of spam, a player can send 20 invites a minute and have 5 waiting from different players at once; a new invite from someone replaces their older one. Friend changes and searches are rate limited too: if you see *Too many …; try again in a minute*, wait a minute.

The details, for server operators too: [docs/friends.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/friends.md).
