# Running a Network

A **network** is a group of servers that share friends through a **coordinator**: a small service one person runs for the group. The community network is one; you can run your own for your community, completely independent of it.

> **Note:** The community network takes no outside servers: it's a service the project's maintainer runs with this software. Run a network of your own instead; it gets everything below.

## What a coordinator gives you

- **Shared friends and blocks:** friends on one server are friends on every server of the network.
- **One name per player:** each name belongs to one player across all your servers.
- **A server directory:** players type your network's address (e.g. `play.example.com`), the launcher pings every server and sets them up on the best, and its server menu switches between them in one click.
- **Friends on other servers:** the launcher and overlay show where friends are playing.
- **Global stats and leaderboards** across the network.
- **Automatic updates:** each signed release is rolled out to your servers, one first, then the rest.
- **An admin UI:** players and where they are, what's being played, load, bandwidth, matches, players' reports, alerts to Discord or Slack, and the update rollout.
- **Fair play:** players' reports from the game, match recordings to replay, and bans that hold for the PC (from 0.5.0).
- **Maintenance windows:** book downtime for a server or the whole network, and players' launchers and games warn them ahead of it.
- **Failover (optional):** a standby coordinator on each server, which takes over when the coordinator's machine goes down.

The full reference: [docs/friends.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/friends.md) (what the coordinator knows and trusts) and [docs/operations.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/operations.md) (updates, metrics, the admin UI).

## Shapes

| Shape | Machines | For |
|---|---|---|
| **Server and coordinator together** | 1 | The first server of a group; others can join later |
| **Join a group** | 1 per server | Each further server |
| **Coordinator on its own** | 1, plus the servers | A group with no "main" server |
| **One matchmaking server with relays** (from 0.5.0) | A coordinator, the matchmaking server, a relay per region | Everyone finds everyone: the community network's shape |

**Give the group one address.** Hand out the coordinator's name (`play.example.com`) and give each server a regional one (`eu.example.com`, `oceania.example.com`). With one matchmaking server, hand out its name instead.

### One matchmaking server with relays

Players on different servers can't play together, so a network whose players should all find each other can have one **matchmaking server** that everyone signs in to, and small **relays** near each region's players: a NAT helper and relay alone, with no game services. Matches still run between the players' games; the launcher pings the relays and the game uses the nearest. With the installer: `--matchmaking` on the matchmaking server, `--role relay --ticket-key <its relay-pass key>` on each relay, and `--matchmaking-server <its id>` on the coordinator. Each relay can stand by for the matchmaking server. The steps: [docs/deploying.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/deploying.md#one-matchmaking-server-with-relays); moving an existing network of regional servers onto one, accounts and friends included: [docs/cutover.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/cutover.md).

## Setting it up

All with the Linux installer ([Hosting a Server](Hosting-a-Server#on-linux-with-the-installer)).

**The first server, with the coordinator:**

```sh
sudo bash install-server.sh --yes \
  --domain eu.example.com \
  --coordinator-domain play.example.com \
  --server-name "Example Europe" --region Frankfurt
```

**Or a coordinator on its own:**

```sh
sudo bash install-server.sh --yes --coordinator-only --coordinator-domain play.example.com
```

**Each further server** needs the **join token**. On the coordinator's machine:

```sh
sudo bash install-server.sh --show-join-token
```

Copy it to the new server as a file, privately, then:

```sh
sudo bash install-server.sh --yes \
  --domain oceania.example.com \
  --coordinator https://play.example.com \
  --join-token-file token.txt \
  --server-name "Example Oceania" --region Sydney
shred -u token.txt
```

`--status` on each server shows whether it has joined. Within a minute or two it's in the directory: `curl https://play.example.com/v1/servers`.

**Moving the coordinator to a new name** later works the same way: each server runs the installer with `--coordinator https://<new name>` and the join token again, and keeps its membership ([docs/failover.md › Moving a coordinator to a new name](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/failover.md#moving-a-coordinator-to-a-new-name)). Without the token it stays unjoined, and its log says *join_token is empty*.

### The join token

**Anyone with the join token can add a server to your network, and a member server can change friendships and blocks between players on it.** Give it only to people you trust, over a private channel, never in a public issue or chat.

```sh
sudo bash install-server.sh --rotate-join-token   # a new one; servers that already joined keep working
```

To remove a server, run `remove-server` with its id (in the directory and in that server's `server-id.txt`), then rotate the token. See [docs/deploying.md › The join token](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/deploying.md#the-join-token).

## Updates

Servers in a network update themselves:
1. The coordinator checks GitHub every 10 minutes for a release signed with the release key. Unsigned releases are never rolled out.
2. **One server goes first** (the quietest): it must run the release and keep reporting for 10 minutes, or the rollout halts. From 0.4.5 it's never the server on the coordinator's own machine: that one (and with it the coordinator) updates last, once every other server runs the release, or after two hours at most.
3. **The rest follow** when they have no players on, and by two hours into the stage at the latest.
4. Each machine's updater checks the signature again, keeps the previous release, and **puts it back** if the new one doesn't come back healthy.

Players' launchers show when their server updates, in their own time zone. Admins can pause, pin, halt or roll back in the admin UI. From 0.5.4, **Update every server now** (Releases › More) installs the release on every server at once, players on or not, without a window or the canary: games in progress are cut off as their server restarts, for about two minutes. Relays go one at a time, the matchmaking server after the rest, the coordinator's machine last.

**With a matchmaking server** (global matchmaking): from the rollout after 0.5.4's, the matchmaking server updates once every other server but the coordinator's machine runs the release, and the coordinator's machine after it. Until then the two waited for each other for two hours; for 0.5.4's own rollout, ask the matchmaking server's updater by hand once the others run it (`echo 0.5.4 > /var/lib/5th-echelon/update-request` on its machine). A server that doesn't install updates (`--no-auto-update`), or still runs an old release a day after a rollout, leaves the directory. No update starts on a server during its [maintenance window](#maintenance-windows).

**After a rollout that changes the server's settings** (0.5.2 does), run `install-server.sh` once on each machine, as for any change of settings: for 0.5.2 it adds the HTTPS tunnel's route to Caddy, keeps Ubuntu's needrestart from restarting the services after a library update (that dropped every game on a server), and hands the system's reboots to the server (below). The updater installs the programs but doesn't re-run the installer.

**0.5.5: run `install-server.sh` once more on each relay** (with its usual settings) after it runs 0.5.5. It adds the Caddy routes that pass a player's sign-in, the game's online services and the launcher's calls on to the matchmaking server (signing in through a relay), and marks the relay as able to (`[role] sign_in`). Until then the relay doesn't offer it, so nothing changes for players.

**0.5.8: run `install-server.sh` once more on each server** (with its usual settings) after it runs 0.5.8. It keeps players' HTTPS tunnels open when Caddy is updated or reloaded (before, every tunnel closed at once), and has HTTPS connections offered smaller packets (one nftables rule of its own, set at boot by `5th-echelon-mss.service`; left out with `--no-firewall`), so a player on a line that carries slightly smaller packets (PPPoE, a VPN) no longer has their tunnel stall. Relays on 0.5.8 take the sign-in tunnel over UDP on the helper's port, which is already open.

**0.5.9** needs no installer re-run: the updater's install is enough.

**The system's reboots** (from 0.5.2) happen only when nobody is on the server: in its quiet hours (set on the server's page, or learned from four weeks of play), or in a booked window. The server drains for 20 seconds, checks again, and has its updater reboot it. A reboot pending over three days is flagged on the server's page, with **Reboot when empty, any hour**.

**Each server checks its own programs** against the release's signed checksums before it starts. The result is in the admin UI's **Releases** page (the **Program** column) and in `install-server.sh --status`, and a program that doesn't match the signed release raises an alert. It never stops a server starting.

> **Note:** **After each server has updated to 0.4.2, run the installer on it once more** (`sudo bash install-server.sh`; it keeps settings, accounts and keys). The update only replaces the programs; the installer turns on the program check, larger uploads for players' reports (8 MB, 3 minutes), BBR for TCP and the admin UI's compression, and backups if `/etc/5th-echelon/backup.env` exists.

## Backups and failover

**Back up the databases off the machine:** write `/etc/5th-echelon/backup.env` with the bucket keys and run the installer again. From 0.4.6 each database goes to Cloudflare R2 as a snapshot every 2 hours (unchanged ones skipped, a week of them kept), with a daily archive to Backblaze B2. Before, Litestream streamed every change, which ran past R2's free requests. On a server set up before, `sudo bash install-server.sh --backups-only` switches it. Backups need 0.4.2 or newer, whose databases use SQLite's WAL mode; on an older release, run the installer again once the server has updated. Guide: [docs/backups.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/backups.md).

**Session events** (what the Sessions page is built from) are kept in the coordinator's database for 14 days (30 before 0.5.8), then moved to an archive bucket: set `FE_ARCHIVE_R2_ENDPOINT`, `FE_ARCHIVE_R2_BUCKET`, `FE_ARCHIVE_R2_KEY_ID` and `FE_ARCHIVE_R2_SECRET` in a file the coordinator's service reads. Without a bucket nothing leaves the database, and an alert says so. Each server's events are capped (1,000,000 from 0.5.8); at the cap the oldest log lines and room updates are shed to make room, never joins, sign-ins, crashes, fair-play or witness events, and the Alerts page says when that happens. Before 0.5.8 the cap was 500,000 and new events past it were dropped.

**Failover** keeps the network going when the coordinator's machine is down. Each game server runs a standby coordinator; when the coordinator has been unreachable for 3 minutes, the next server in line checks the others can't reach it either, restores it from its latest snapshot (up to 2 hours old; run `backup.sh snapshot` on the coordinator's machine before a planned takeover), and takes over its name. Matches and sign-ins on each server carry on throughout.

It needs:
- every server on 0.4.2 or newer, with the API over HTTPS;
- backups (above) on every server, to the same R2 bucket;
- the coordinator's name **proxied** through Cloudflare, with an Origin certificate on every server, and a Cloudflare API token that can edit the zone's DNS (`/etc/5th-echelon/standby.env`);
- the coordinator's name **one level below your domain** (`play.example.com`, not `play.group.example.com`): Cloudflare's free certificate covers only `*.example.com`, and a deeper name fails with a TLS error for every launcher and server;
- nothing in Cloudflare that blocks or challenges the servers: Bot Fight Mode off, no *I'm Under Attack*, WAF rule or security level on the coordinator's name. Servers run in data centres, which Cloudflare often blocks outright ("Sorry, you have been blocked"). From each server, `curl -sI https://play.example.com/v1/info` should answer 200;
- `--standby NAME=HOST,...` on each server, listing the group in the order they take over.

```sh
sudo /opt/5th-echelon/coordinator standby --status      # where the coordinator runs, and who'd take over
sudo /opt/5th-echelon/coordinator standby --take-over   # move the coordinator to this server
```

A replaced server stands down when it's back; moving the coordinator home is your choice. From 0.5.0 chat carries on after a takeover without restarting the member servers: no message is skipped. Guide, with a drill to test it: [docs/failover.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/failover.md).

## The admin UI

In the launcher's look, redrawn for 0.5.0: a side menu in groups (**Support**: Support, Reports, Chat and names; **Network**: Overview, Servers, Live matches, Sessions, Traffic; **Game health**: Crashes; **Operations**: Releases, Roadmap, Alerts, Admins and security), and a top bar with **Find a player** (by name, account number or identity; <kbd>/</kbd> jumps to it), who's playing now, and light or dark.
- **Inbox** (the first page) gathers everything waiting on an admin: support conversations, players' reports, reported chat messages, new crashes and open alerts, newest first. Pick one to deal with it beside the list (<kbd>j</kbd> and <kbd>k</kbd> step through, <kbd>o</kbd> opens it on its own page); the side menu counts what's waiting.
- **A player's page** (from Find a player, or any name): who they are and their state at a glance, what you can do (kick, ban, rename or ask them to, reset their password, allow other builds, delete the account), and tabs for their last 5 days of activity, their sessions, moderation, fair play and loadouts.
- **Live matches** shows every game open now on every server: the map and mode, public or private, the host, and everyone in it with their ping and whether the relay carries them.
- **Traffic** has Live traffic, Bandwidth and Activity as tabs; **Admins and security** has the audit log.

Turned on with `--metrics-domain`, served only through Cloudflare, with an Origin CA certificate:

```sh
sudo bash install-server.sh --metrics-domain admin.example.com \
  --metrics-cert origin.pem --metrics-key origin.key
sudo bash install-server.sh --add-admin yourname    # prints a one-time setup link
```

- **Use a name one level below your domain** (`admin.example.com`, not `admin.play.example.com`): Cloudflare's free certificate doesn't cover deeper names.
- **Sign-in** takes a password and a passkey or authenticator app (or a passkey alone), with recovery codes. Sessions end after 30 minutes idle.
- **Restrictions** by address range and country, under **Security**. Locked yourself out? `sudo bash install-server.sh --admin-open-access`.
- **Lost a second factor?** `sudo bash install-server.sh --reset-admin NAME` gives a new setup link.
- **Your own account:** change your password, make new recovery codes, add passkeys, and end your other sessions.

Step by step: [docs/operations.md › The admin UI](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/operations.md#the-admin-ui).

### Notices to every player

**Updates › Notices to every player:** post a one-line notice (**Known issue**, **Fixed** or **News**: a known problem, a fix, news of a hotfix), edit it or end it; it can end by itself after a few hours or days. Three can be live at once. Every launcher shows them above **Play** within a minute, and each server passes them to its games' overlay to show once. Each post, edit and end is in the audit log.

### Maintenance windows

On the **Releases** page, book a time a server, several, or the whole network (the coordinator itself) will be down: the start in your own time (with UTC beside it), how long, and a note for players, e.g. "Moving to a faster machine". A preview shows what players will read. The work is yours to do.

**Who can play** (from 0.5.2): **Only testers** (ticked by default for new windows) closes the server, or the whole network, to everyone but testers while the window is under way: sign-ins and the API are refused, and the players on are signed out as it starts. Make a player a tester on their page (**Moderation › During maintenance**). Untick it for a window that only warns, as before. The server keeps the windows on disk, so the closure holds through a restart while the coordinator is down.

- **Launchers** show it under **Play** on the day, or from 12 hours before, in each player's own time, and tag the server in the server menu. From 30 minutes before they offer a server that stays up, and while the server is down, **Play** waits.
- **The game's overlay** warns 10 minutes before, with the note (*Closing for maintenance* when it keeps all but testers out), and says *Closed for maintenance* once it has.
- **A closed server's launchers** say *Closed for maintenance until …* in the player's time, wait, and sign in again every minute; Support still works.
- **No update starts** on a server during its window, or the network's.

Cancelling a window takes it off launchers within a minute. More: [docs/operations.md › Maintenance windows](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/operations.md#maintenance-windows).

### Players' reports

Reports players send from their launcher (**Settings › Feedback**) arrive in the admin UI's **Reports**, where you can reply (the player reads it in their launcher), with their logs (redacted on their PC) and the server's own log lines about that player, and can be posted to your alert chat. **Sessions** shows each player's time on the servers and what went wrong (refused sign-ins, failed joins, dropped matches, and reports the server refused, with why). Each joined room shows both players' ping to the server and whether the relay carried their traffic; **Relayed round trip** gives what the relay costs relayed players, over the period. Each stay says how it ended: left, removed by the host, the connection dropped, the game restarted or crashed, or timed out. Players' games also send their log when something goes wrong: **Reports › Game logs**, linked from their Sessions row.

From 0.4.6:
- **Beta logs:** a player with a [beta feature](Launcher-Settings#beta-features) on sends the game's whole log each time the game closes. These arrive under **Reports › Automatic**, tagged `beta` and the beta's name, up to 12 a day a player, apart from the player's own reports.
- **The game's sessions:** a game's Sessions row shows each change of its match and lobby sessions (*Online sessions: match open, lobby locked, in a match*). These are there to find what marks a Spies vs Mercs round under way.
- **The match queue** (0.5.5): each step of a player's wait for a full match (*Queued for match 12: place 1 of 2 (full)*, *Let in from the queue*, *Left the queue*), so a report that the queue didn't work can be followed. And the players a game couldn't reach in a failed join (*unreachable*), and moves to the relay that last a week.

Two things in 0.4.5 make these readings truer: a game that quits normally tells the server, so its connection going isn't counted as a drop or a restart and no log is asked for; and a room closing as a player joins it counts as one failed join, not two. A report's server lines leave out the packet traces, so they reach back to when the problem happened.

### Fair play

From 0.5.0, with every server on 0.5.0. None of the players' checks acts on its own: what they find is for you to look at.

- **Report a player:** players report someone from their overlay's **Match** tab (who's in their match, or was in the last 30 minutes), with why and what happened. Reports arrive in **Reports** with the server's log of the reporter's session, the room and the player, and show on **Sessions**. One report of a player every 6 hours from each reporter.
- **What the game checks:** a game whose clocks run faster than real time (a speed hack), or whose code isn't as it shipped, tells its server; it shows on **Sessions**.
- **Known cheats and cheat tools** (0.5.8): a code change at one of the places the public cheat tables and trainers change is reported as *check trainer*, with the cheat's name and the DLLs loaded into the game from outside Windows (name, size, SHA-256); *check tools* names known cheat tools running beside the game (only recognised names are sent). Content unlockers are excused like mods.
- **Held values** (0.5.8): ammo unchanged across 15 shots, health put back after a hit, the execute meter full after executes, a gadget listed twice, and the player's own character moving further at once than running covers. Each fair-play line's reports made in a match with other players are counted and listed first, and the player's page marks them.
- **Not counted** (0.5.9): from 0.5.9 the weapon check reads only the player's own weapons (*own weapon with a cheat switch on*), and held health needs a hit of at least a tenth of the health (and 5 points) with nine tenths of it back within half a second (the line ends *from &lt;health before&gt;*). 0.5.8's weapon reports naming only `m_bUnlimitedAmmo` (another character's gun) and its health reports too small to be a hit undone, or from below 0, are judged noise, those already stored too: listed faint and last with the reason on the Fair play tab, *(not counted: …)* on **Sessions**, not warnings on the Activity timeline, and left out of the Fair play pill, the player summary and the home page's meters. Nothing is deleted.
- **The game's files:** a game signs in with one-way hashes of the game's own files that change play (executables, DLLs, Ubisoft's DLL, script and data packages) and the names of other such files beside them. **Sessions** shows *Game files differ* for a player whose copy of a file fewer than 3 others share, once 10 players or more said that file (an edited file, or a crack's DLL; Steam and Ubisoft Connect copies each have their own common hashes), and notes a rare file beside the game (a loose `.ini` override). A modified add-on can send anything: evidence, not proof.
- **Stats far from normal:** **Players › Leaderboards** lists stat gains far past what the network's players make in a minute of play, and records far past everyone's, each named in the game's own words (*Kills · SvM Classic · Spies vs Mercs, per game mode*), with **Remove stats**. Its mode list names the five Spies vs Mercs modes.
- **Hosts whose matches end early:** **Sessions** flags a host who ended three matches, with players in them, within two minutes of the round starting.
- **Witness reports:** players' games tell their server of other players moving faster than the game allows. **Sessions** shows a player as a problem only once two witnesses on different PCs and networks saw it, in two matches.
- **Bans hold for the PC:** the launcher and the game send one-way hashes of the PC's hardware ids when they sign in, and the server adds a hash of the player's network (never the address). Servers keep them in memory only; the coordinator keys them again with a secret of its own, for 180 days after a player was last seen or while a ban runs. A player whose PC shares two ids with a banned player's is banned too, for as long as that ban runs: *Banned for their PC* on their player page. One id in common, a new account on a virtual machine, or a new account that looks like a banned player back (the same network, mostly the same friends) is only flagged there for you. The page says what a PC shares, never the ids.

### Crashes

From 0.5.0, players' games send the previous run's crashes and freezes when they next start (with the diagnostics agreement, redacted on the PC), so a crash that closed the game is seen even when nobody sends a report. **Crashes** groups them by where in the game's code they happened, with the players hit, how often each ended the game, the releases, and the latest one's details: what the game was doing (match, mode, map, time since its last save), the registers and the code there, and its callers.
- Mark a group **fixed** in a release (it shows if it comes back), **known** or **watching**.
- A new crash that hits three players in a day raises an alert, as does a fixed one coming back.
- The page also shows how often each of the add-on's crash fixes kept a game going, and the game builds where one didn't go in.

### Match recordings and replays

Players' games record each match and send it to their server (players can turn this off: [Launcher Settings › Fair play](Launcher-Settings#fair-play)). On the **Sessions** page:

- **A match recording** in a player's row opens the **Replay** page: the match from above, where everyone was, faced and shot, and who killed whom.
- **3D** on the Replay page shows the match among the map's real walls, floors and props, each player as a figure in their team's colour, cut away above a height to see inside, with a camera to fly or follow a player. It needs the map's file (below).
- **Replay the whole match**, on the page of a match from Sessions, plays every player's recording of it together: each player as their own game recorded them, the others filled in from whoever saw them best. Its table says, for each player, how far the others' games saw them from their own recording: a doctored recording, or rubberbanding, shows as metres.

**The map files** come from your own copy of the game, never from the network. Run `map-geometry.exe` (it comes with the release) once:

```
map-geometry.exe "<game folder>" <out folder>
```

The game folder can be the game's install folder or its `src\SYSTEM`. It writes a `.femg` file for each Spies vs Mercs map (about 3-4 MB, a second each). Load the map's file on the Replay page (**Load the map file…**); your browser keeps it. Keep these files to yourself: they're made from the game.

**Where recordings are kept:**
- Each server keeps players' recordings in its `data/recordings` for a week, at most 3 GB (the oldest go first): at most one a minute and 40 a day from each player, each at most 7.5 MB.
- The coordinator fetches one only when an admin opens it from the Sessions page, and keeps it 14 days (at most 4 GB) in its data folder's `recordings`, never in its database.

### Which client builds your servers take

From 0.4.5 the launcher and the game add-on send a fingerprint of their own file (its SHA-256) when they sign in, and the coordinator knows the fingerprints of the project's signed releases. **Security › Client builds** sets what happens to anything else (a modified or development build, or a client older than 0.4.5):
- **Report** (the default): it's let in and noted on **Sessions** as *Not one of the project's releases*.
- **Enforce**: it's refused, except for identities you allow (developers: **Allow other builds** on their player page).

Check Sessions before enforcing, and enforce only once your servers refuse clients older than 0.4.5. A client can be made to send a release's fingerprint, so this stops honest modified builds and casual tampering, not a determined attacker. Whatever the setting, only the game's own sign-in lets the game in (a current launcher's no longer vouches for an outdated or refused game).

**Support** (the community network's coordinator only): each player's conversation with the admins, with their accounts and the logs they sent. Answer there and mark it waiting or resolved; **Message** on a player's page writes to them first.

### Players' names

Every new name and rename is checked against the name rules (no slurs or hate, no web addresses; swearing is allowed). When a server starts, it checks the names it already has: a player whose name breaks the rules is asked to choose another, and the game isn't let in under that name until they do. The server's log lists them (*player name(s) break the rules; asked to choose another*), and **Sessions** shows their refused sign-ins (*its name breaks the rules, and it hasn't chosen another*).

On a player's page:

- **Ask to rename** flags a name the word list missed: the player's launcher and overlay ask them to choose another, and the game is kept out until they do.
- **Allow name** is for a name the rules flagged by mistake, usually after the player asks for a review in **Support**: the flag goes, and the name is kept as checked, so the check on start leaves it alone.
- **Rename** gives the player a name you choose. The word list doesn't apply to an admin's rename (the other rules do), so it's also how to grant a name the rules refused when the player tried it.

## Privacy

The admin UI shows counts and cities, never players' addresses. Players' launchers report their ping to each server, from which only the city is noted. Player activity sent to the coordinator uses anonymised ids. The details: [docs/operations.md › Privacy](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/operations.md#privacy).

## Listing your network

Public servers and networks can be listed in [docs/community-servers.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/community-servers.md) with a pull request: one row, with an address players can type.
