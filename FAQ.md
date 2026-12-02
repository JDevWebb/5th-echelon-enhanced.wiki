# FAQ

**Jump to:** [The basics](#the-basics) · [Setting up](#setting-up) · [Playing](#playing) · [Accounts](#accounts) · [Privacy and safety](#privacy-and-safety) · [Servers](#servers)

## The basics

### What is 5th Echelon Enhanced?
Community servers for *Splinter Cell: Blacklist* multiplayer, which Ubisoft no longer runs, plus a launcher that sets the game up to use them. It continues [5th Echelon](https://github.com/unixoide/5th-echelon) by unixoide, with internet play without a VPN, friends, a new launcher and much more.

### Is it free?
Yes. The software and the community servers are free.

### Do I need my own copy of the game?
Yes. 5th Echelon ships no game files. You need *Splinter Cell: Blacklist* for PC, from Steam or Ubisoft Connect.

### Is it official?
No. It's a fan project, not affiliated with or endorsed by Ubisoft.

### Which modes work?
Co-op and Spies vs Mercs: Find Teammate, Quick Match, lobbies, and invites into lobbies and private matches. Stats and leaderboards are kept too.

### Does it work on Linux or Steam Deck?
Yes: there's a native Linux launcher, and the client works under Proton and Wine. See [Linux and Steam Deck](Linux-and-Steam-Deck).

### What about GOG or Epic copies?
They aren't detected automatically. If your copy is one of the supported game versions, choose its folder in **Settings › Game**. If the launcher says the version isn't supported, try **Try to identify**.

### Do Steam and Ubisoft Connect players play together?
Yes, in any language: their game data is the same.

## Setting up

### Do I need a VPN like Radmin or Hamachi?
No. The server tells your game its public address and relays matches when a router can't be reached. You can leave Radmin, Hamachi and the like installed. See [Playing Over the Internet](Playing-Over-the-Internet).

### Do I need to forward ports?
No. The launcher asks your router to forward the game's port when it can (UPnP / NAT-PMP), and the server relays the match when it can't.

### Do I need to uninstall the original 5th Echelon first?
No. See [Coming from 5th Echelon](Coming-from-5th-Echelon).

### Does it change my game files?
It installs one DLL (`uplay_r1_loader.dll`) into the game folder, keeping the game's own as `uplay_r1_loader.orig.dll`, and writes its settings next to it. **Settings › 5th Echelon client › Uninstall…** puts the original back. See [Files and Folders](Files-and-Folders#undoing-the-install).

### My antivirus flags it. Is it safe?
It's a false positive, common for programs that hook games. Check your download against the release's checksums, then restore it and add two exclusions: [Antivirus Warnings](Antivirus-Warnings).

### Where do I download it?
Only from the project's [releases](https://github.com/JDevWebb/5th-echelon-enhanced/releases/latest). Don't trust copies elsewhere.

## Playing

### How do I play with a friend?
Both of you: same server. Add each other in the overlay (<kbd>F5</kbd> › Find players › Add friend). Then one hosts a lobby and invites the other (overlay or the game's friend list). See [Friends and Invites](Friends-and-Invites).

### My friend is on another server. Can we play together?
On the same server, yes: from 0.4.6 **Join** beside a friend takes you into their party or public match ([Joining a friend](Friends-and-Invites#joining-a-friend)). Not across servers: matches stay on one server. The Squad tab on the launcher's Play screen shows where they are, with **Join** to move you to their server. Cross-server play is on the [roadmap](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/roadmap.md).

### Which server should I choose?
The launcher picks the one with the lowest ping. Pick the one your friends are on if that matters more.

### Co-op is locked. Why?
Co-op and Spies vs Mercs need rank 5. The launcher makes or raises your save to rank 5: press **Raise to rank 5** or **Set up a save** in the Status tab. See [Save Games](Save-Games).

### Can I play co-op with more than two, or Spies vs Mercs with fewer than four?
Yes: in a lobby, press <kbd>F5</kbd> › **Match** and change **Players needed to start** and **Most players**. Above the mode's own size (8 for Blacklist, 4 for Classic, 2 for co-op), some players' games can crash or freeze: the overlay says so.

### What does "relayed" mean, and is it bad?
Your match goes through the server, because your router couldn't be reached directly. It works the same, with a little more delay. Turning UPnP on in your router usually makes it direct.

### Why does it say "1 note"?
A note is amber: worth knowing, never a reason not to play. The Status tab says what it is.

### Is there an in-game menu?
Yes: <kbd>F5</kbd> opens the overlay, for friends, invites, match settings and server status. See [The In-Game Overlay](The-In-Game-Overlay).

### What's coming next, and can I suggest something?
On the community network, the launcher's **Intel › Roadmap** shows what's shipping, what's next and what's later, and **Suggest a feature or improvement** sends your idea to the project's admins. Their answer shows there under **Your suggestions**. See [The Launcher › Intel](The-Launcher#intel).

## Accounts

### What's my password?
You don't have one to remember. Your identity signs you in. (The launcher keeps a random password per server behind the scenes.)

### How do I change my name?
**Settings › Servers and accounts › Rename**. Friends carry on.

### I'm moving to a new PC. What do I need?
Your identity, copied **before** you connect on the new PC, and your save if you want it. See [Moving to another PC](Your-Account-and-Identity#moving-to-another-pc).

### I reinstalled Windows and lost my identity. Can I get my account back?
Not by yourself: the account can only be signed in to with that identity. You can start a new account; the server's admins may be able to help with your old name.

### Does my progress carry over between servers?
Your save (unlocks, campaign) is on your PC, so yes. Your name and friends follow you within a network. Stats and leaderboards are global across a network too.

## Privacy and safety

### What does the launcher send, and to whom?
- To the server you play on: what the game needs to sign in and play, and, if you agree, the game's diagnostics while you play and reports after a game.
- From 0.5.0, to the server you play on, for fair play: one-way hashes of your PC's hardware ids at sign-in, your game's recordings of your matches, its witness reports of players moving too fast, what its speed and code checks find (from 0.5.8 with the names of known cheat tools running beside the game, never a list of your programs), and one-way hashes of the game's own files (its executables, DLLs and script packages) with the names of other such files next to them. See [Launcher Settings › Fair play](Launcher-Settings#fair-play), which also says how to turn recordings and witness reports off.
- To the network's coordinator: your pings to its servers (only your city is noted).
- To the community network's coordinator, from **Intel › Roadmap**: the suggestions you send, with your name, server and launcher version, signed with your identity.
- To GitHub: update checks.
Before any log leaves your PC, your PC's name, user folder, Windows account name and internet address are removed. See [Reporting a Problem](Reporting-a-Problem).

### How long is it kept?
Match data, including replays and play time, is kept only for fair play reviews and to improve the community network. It is deleted when it is no longer needed for these purposes. The network's admins review what is kept every three months and delete what is no longer needed.

Your match hours (shown beside your name) are kept while your account exists and deleted with it. To have your account and its data deleted, ask the admins through **Support** in the launcher. A recording another player's game made of a match you were in stays, with your name as it was then, for reviewing the other players.

### Can other players see my IP address?
Matches run peer to peer, as in the original game, so the players in your match exchange network addresses. That's how the game has always worked. Through the relay, they see the server's address instead.

### Can server operators see my password?
Each server gets its own random password, so no operator sees a password you use anywhere else. The community servers use HTTPS for sign-ins.

### Is it safe to join any server?
A server you join can see your name and play, and a server in a network can change friendships between players on it. Join servers and networks you trust. The launcher warns about servers without encryption.

## Servers

### Can I run my own server?
Yes, on Windows from the launcher, on a Linux VPS with one script, or in Docker. See [Hosting a Server](Hosting-a-Server).

### Can my server join the community network?
No: the community network is run by the project's maintainers only. Run a network of your own, with your own coordinator: [Running a Network](Running-a-Network). You can list a public server in the [community servers list](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/community-servers.md).

### The servers are down. What now?
They restart briefly when they update, or go down for booked maintenance, and the launcher says when. Report outages in the [issues](https://github.com/JDevWebb/5th-echelon-enhanced/issues).
