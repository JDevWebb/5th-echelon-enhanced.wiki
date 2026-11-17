# The Launcher

From 0.5.0 the launcher has a new look, the same on Windows, Linux and the Steam Deck: `launcher.exe` on Windows, `launcher-linux-x86_64` on Linux ([Linux and Steam Deck](Linux-and-Steam-Deck)).

The screens are in the menu on the left, each an icon with its name under it: **Play**, **Matches**, **Friends**, **Servers**, **Chat** (on the community network), **Intel** (news and the roadmap), and at the bottom **Support** (on the community network) and **Settings**. The 5th Echelon Enhanced mark at the top takes you back to Play. **Friends** shows a dot while friend requests wait for you, and **Chat** one for messages you haven't seen.

At the very bottom is **the version**. Click it to see [what's new](#whats-new) again.

**Dark or light:** the button in the title bar (beside minimise) goes from Dark to Light to *As the system* (Windows' or your desktop's own choice), and Settings › Display has the same choice. The game's art on Play stays a dark scene in both. The overlay in the game takes the launcher's look when you press Play.

The window can be resized, maximised or made full screen with <kbd>F11</kbd>, and everything scales to fit. <kbd>Ctrl</kbd> + and <kbd>Ctrl</kbd> − make everything bigger or smaller; <kbd>Ctrl</kbd> 0 resets it. Every screen works with the keyboard too: <kbd>Tab</kbd> moves between controls, the arrow keys move in menus, and <kbd>Esc</kbd> closes a menu or a window.

## Play

<p align="center"><img src="images/play-ready.png" width="720" alt="The Play screen"></p>

### The profile card (top right)

Your name on the current server and your identity's short id (e.g. `ID DNIC-JULS`). Click it to open [Settings › Identity and friends](Launcher-Settings#identity-and-friends). It says **No account yet** or **No identity yet** before your first Connect.

### The launch bar

- **The server card** shows the server you're on, its region, your ping and the players online. Click it for the [server menu](#the-server-menu). For a server outside the community network, its caption says who runs it: **Self-hosted** for a server on no network (your own, a friend's, a LAN party's), or the other network's name for another group's. Hover it for what that means.
- **Play** starts the game (on Windows it runs the game directly; on Linux with Steam, it asks Steam to start it). Under its name it says where you stand:

| Under Play | Meaning |
|---|---|
| **Ready to play · everything checked** | All good |
| **Ready to play · 1 note** (or *n* notes) | Fine to play; the Status tab has something worth knowing (amber) |
| **1 thing to fix** (or *n* things) | Something red in the Status tab. The button becomes the fix (e.g. **Fix 2 things**, or the one fix's name), or **See what to fix**. To play anyway, use the arrow beside it |
| **Checking…** | The checks are running. Play waits, with a spinner, until they're done |
| **Checking game files…** | The launcher is noting the game's files for your sign-in ([fair play](Launcher-Settings#fair-play)): a few seconds the first time, after that only when a file changed. Play waits, with a spinner |

While the game runs, the button says **In game**. Before the setup is done it says **Find the game** or **Choose a server**, and while your server updates, **Server updating** with when it's back.

- **The arrow beside Play** offers **Play SvM** and **Play Coop** (from 0.4.6): they start the game straight into the Spies vs Mercs or Co-op online lobby, with no intro videos, no title screen and no key to press. The launcher remembers your choice, and so does the game: started from Steam afterwards, it goes to the same lobby until you choose plain **Play** again. A start for a friend's **Join** goes to the join instead. A game that can't get online shows its own message and goes on to the menu as usual. On an install another tool manages, only plain Play is offered.
- **Choosing your match** (from 0.5.0, on a 0.5.0 server): the same menu has **Choose a match…** (it opens the [Matches](#matches) tab), **New SvM match** and **New Co-op match**.
- **Beta features on:** while any [beta feature](Launcher-Settings#beta-features) is on, a line under the launch bar says so, and that the game's log goes to the server's admins after each game.

### Matches

From 0.5.0, on a 0.5.0 server: **Matches** in the side menu (or **Choose a match…** beside Play). Quick match puts you in whichever open public match it finds; here you pick for yourself.

- **The list:** every public match on your server, updated every few seconds: mode and map, its host (and a friend of yours in it), players out of seats, what it's doing (*In lobby · waiting for 3 more*, *Round starting*, *Round 2 under way · 6 min*, *Between rounds*, *Results*) and your ping to its host (in steps of 25 ms). Filter by mode, show or hide matches under way and full ones, put your friends' first, and sort by ping, players or age.
- **A match picked** shows who's in it: the host, who came together as a party, your friends and their ping from you, and once a round runs, who's a spy and who's a merc (from the host's game, 0.5.0 on); the match settings (time limit, score limit, respawn times); and **Join this match**, which starts the game first if it isn't running.
- **Under way:** from 0.5.5 (on a 0.5.5 server) a match whose round has started is joined like any other: *Under way: you join mid-round*, on a team.
- **Full:** **Join when a seat opens** puts you in its queue (*In the queue · 1 of 2*): the game starts if it isn't running, and you join by yourself, mid-round if need be, when a seat is yours. Press it again to leave the queue. Before 0.5.5, a match under way offered *Join when this round ends*.
- **Not listed:** a match with someone you've [blocked](Friends-and-Invites#blocking), or who blocked you (the line under the list counts the ones with someone you blocked), and private matches (only counted).
- **On a server before 0.5.0** the tab lists the open matches without who's in them.
- **New SvM match** or **New Co-op match** starts one of your own, whatever is open: for the next 5 minutes (or until you host) your matchmaking skips every open match and you host. If the game isn't running, it starts in that mode's lobby; start matchmaking there. The second line on Play says **a new match** while it holds. **Join open matches again** takes it back.

Quick match also leaves out matches with someone you've [blocked](Friends-and-Invites#blocking) in them.

The overlay's **Match** tab does the same in the game: [The In-Game Overlay › Match](The-In-Game-Overlay#match).

### The server menu

<p align="center"><img src="images/play-menu.png" width="720" alt="The server menu open on a group's network: its three servers, best first, each with region, name, host, ping and players online; the closest marked Best for you; Ping again; and a link to the Servers screen"></p>

On a network of several servers (on the community network there's one), the network's servers, best first, with your ping and how many players are on each. **Pick one and you're switched there at once**, signed in with the same name and with your friends. If you have no account there yet, one is made for you with your usual name. **Ping again** measures again. The arrow keys and <kbd>Enter</kbd> work too.

For anything else (a server of your own, a LAN party, another group's network), use **Servers ›** at the bottom.

### The Status tab

Beside the launch bar are two tabs: **Status** and **Squad**. Status opens first when something needs fixing (it then says **Status · fix**), Squad otherwise.

**Status** is the launcher's checklist. When everything is fine it shows a short summary; when something isn't, it shows only the problems, each with a button that fixes it.

<p align="center"><img src="images/status-problem.png" width="720" alt="The Play screen with 1 thing to fix: the Status tab lists a Playing through NordVPN note and No save game yet, with Set up a save, All checks, Check again, Connection test and Fix everything; the Play button has become Set up a save"></p>

- **Fix everything** runs the whole setup again on the current server: client, account, network and save.
- **All checks** lists every check, green ones too (**Show less** folds it back).
- **Check again** runs the checks now (they also refresh every 30 seconds).
- **Connection test** opens [Settings › Network](Launcher-Settings#network) and its test.

Every check, and what to do about it, is on **[Status Checks](Status-Checks)**.

### The Squad tab

Who of your friends is online and what they're playing, and how many are offline. A friend in a party or public match on your server has **Join**, which takes you into it (see [Joining a friend](Friends-and-Invites#joining-a-friend)). Friends playing on **another server of the network** are listed as *On &lt;server&gt;* with **Join**, which asks first, then moves you to their server (quit the game first).

Under them:
- **Online now:** other players on your server, with **Add friend** (or **Accept** when they asked you), and **Invite** while the game runs. Right-click one to block them.
- **Playing now:** what's being played on the server.
- **Global · latest** (on the community network): the newest message in [Chat](Chat), and **Open Chat**.
- Friend requests waiting for you, and **Friends, requests and blocked players ›**, which opens the [Friends](#friends) screen.

### The server's news

Under the launch bar, **Intel** shows the server's news, a new item every 8 seconds. **All news** opens the [Intel](#intel) screen.

### The activity bar

Anything that takes a while shows in one bar along the bottom: switching servers, creating your account, installing, the connection test, sending a report, updating. It shows the step it's on, and how many more tasks wait behind it (**Steps** lists each step and how long it took).

When something fails, the bar turns red and stays until you close it:

<p align="center"><img src="images/activity-error.png" width="720" alt="The activity bar along the bottom: Couldn't install the client, with the reason, Try again, Copy details and a close button"></p>

- **Try again** repeats it.
- **Copy details** copies the steps and the error, to paste into an issue or a chat.
- **Without logs** (for a report that wouldn't send) sends it without the attached logs.

The message itself usually says what to do. [Error Messages](Error-Messages) lists them.

### Notices from the admins

When something's wrong across the network, or a fix or news is on its way, the admins post a one-line notice. It shows **above Play** in every launcher within a minute: **Known issue**, **Fixed** or **News**, with when it was posted, in your own time. **Close** hides it until it's changed. If you're in a match, the game's overlay shows it once too.

### Notices under the launch bar

- **An update for the launcher:** a banner at the top, *Version x is available*, with **Update now**, **What's new** and **Later**. See [Updates](Updates).
- **While a new release goes out to the servers:** a notice says when your server updates and is back, in your own time zone, and that you can keep playing until then. If your server already runs a newer version than your launcher, it offers **Update and restart**.
- **When maintenance is booked:** see [below](#maintenance).

### Maintenance

When the admins book maintenance for your server, a notice under the launch bar says so, on the day or from 12 hours before (whichever comes first): when, for how long, in your own time, and the admins' note. The server menu marks that server too, e.g. *Maintenance 8 pm*, or *Back 9 pm* while it's down.

| The notice | What it means |
|---|---|
| **Maintenance today** (or **tomorrow**) | Play until then, and finish your match before it starts |
| **Maintenance soon** | From 30 minutes before: a match you start now may not finish there. **Play on &lt;city&gt;** moves you to the nearest server that stays up |
| **Your server is down for maintenance** | **Play** waits. The launcher checks every 15 seconds and says when it's back, or **Play on &lt;city&gt;** moves you now |
| **Maintenance under way** | The server still answers, so you can play, but it may restart and cut a match short |
| **Taking longer than planned** | It should be back by now; the launcher keeps checking |
| **Closed for maintenance** | The admins closed the server (or the whole network) to everyone but testers: **Play** waits, says until when, in your time, and the launcher signs in again every minute. Support still works. Testers see **Maintenance: testers only** and play as usual |
| **Network maintenance** | The whole network: friends on other servers, the server list and new names pause for a while. Your games carry on, and **Play** works as usual |

## Friends

Your friends, friend requests and blocked players, in four tabs:

- **Friends:** online first, with what they're doing, and **Join** (when you can join their game) or **Invite** (while your game runs). The **⋯** menu has **Remove friend** and **Block**, each asking first. **Playing on other servers** lists friends on another server of your network.
- **Requests:** requests waiting for your answer (**Accept**, **Decline**, or **Block** in **⋯**), and the ones you sent (**Cancel request**).
- **Find players:** who's online on your server, or players by name, with **Add friend**.
- **Blocked:** who you've blocked, with **Unblock**, and what a block does.

Straight after you block someone, **Undo** takes it back. More: [Friends and Invites](Friends-and-Invites).

## Servers

<p align="center"><img src="images/servers.png" width="720" alt="The Servers screen: the network in use, Use another network, A server of your own with a recent server, and On your network with Find on my network"></p>

The community server is set up for you, and a network's servers are in the server menu on the Play screen. This screen is for the rest:

- **Network:** the network in use (the community network, unless you changed it). **Use another network** takes another group's network address, e.g. `play.mygroup.org`, and **Look it up**; its servers then fill the server menu. **Back to the community network** switches back.
- **A server of your own:** a private server for your group, outside the network. Type its name or IP address and press **Connect**. **Recent** keeps your last five, one click each.
- **On your network:** **Find on my network** looks for a server running on your local network, e.g. at a LAN party.
- **Host on this PC:** **Host a server** opens the [Host](#host) screen.

More on networks and servers: [Servers and Networks](Servers-and-Networks).

## Chat

On the community network: Global, your lobby, and messages with friends. See [Chat](Chat).

## Intel

<p align="center"><img src="images/news.png" width="720" alt="Intel, Briefings: the server's news, one open to read, each with Read"></p>

Two tabs:

- **Briefings:** all of the current server's news, as the game's own news screen shows it. **Read more** opens a link in your browser.
- **Roadmap** (on the community network): what's being built for 5th Echelon Enhanced: **Shipping**, **Next** and **Later**, each with its release, and **Requested**, what players have asked for, when the admins show any of it. Offline, it shows the roadmap as last read.

### Suggesting a feature

On the Roadmap tab, **Suggest a feature or improvement** sends an idea to the project's admins:
- **About:** Launcher, In the game, Matches and joining, Servers, or Other.
- **Title**, in a few words, and **Details**: what you'd like, and what it would help with.
- **Send.** It goes with your name, your server and your launcher's version, signed with your [identity](Your-Account-and-Identity), so connect to a server first. Up to 3 a day.

**Your suggestions** lists what you've sent, with its status (*New*, *Planned*, *Done* or *Declined*) and the admins' reply.

## Support

On the community network: write to its admins about anything, with the game's or the launcher's log if you tick them. Their answers show here, and the game's overlay tells you when one comes. More: [Reporting a Problem › Support](Reporting-a-Problem#support-community-network).

## Host

<p align="center"><img src="images/host.png" width="720" alt="The Host screen: Run a server on this PC, with Download the server, and Manage a server, with its address, an admin key and Connect"></p>

Opened from **Servers › Host a server**. Run a 5th Echelon server on this PC for your group, or manage a server you run elsewhere. See [Hosting a Server](Hosting-a-Server#on-windows-from-the-launcher).

## What's new

The first time you open the launcher after an update, **What's new** shows the main changes you'll see and the fixes you'd notice. Changes only the community network has are marked; if you play on another network, it offers **Switch to the community network ›**, once. If you skipped releases, it shows the newest in full and the main changes of up to two before it. It also thanks the players who sent reports for that release. **Got it** closes it; **Full release notes** (or **All release notes**) opens them on GitHub.

Missed it? Click the version at the bottom of the side menu.

## Settings

Eleven sections: Game, Network, Servers and accounts, Identity and friends, Notifications, Save game, 5th Echelon client, Advanced, Display, Feedback and About. Each is described on **[Launcher Settings](Launcher-Settings)**.
