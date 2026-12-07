# Playing Over the Internet

**No VPN and no port forwarding needed.** This page explains how other players reach your game, what to do when they can't, and how VPNs fit in.

## How it works

Blacklist's matches run **peer to peer**: your game talks straight to the other players' games, on UDP port 13000. By itself the game only knows your local address (`192.168.x.x`), which nobody outside your home can reach. That's why the original 5th Echelon needed everyone on one LAN or VPN.

5th Echelon Enhanced fixes that in three steps, all automatic:

1. **Your public address.** When a match starts, the client asks the server's *NAT helper* what your public address looks like from outside, and tells the game to advertise that instead. The game's own NAT probing then gets through most home routers.
2. **A router port.** The client asks your router to forward the match port (UDP 13000) while the game runs, using UPnP, PCP or NAT-PMP, when your router allows it. It's removed when the game closes.
3. **The relay.** When neither works (mobile hotspots, carrier-grade NAT from some ISPs, strict routers, some VPNs), your match goes **through the server's relay**. It adds a little delay; nothing else changes. The relay carries only your game's players: the players in your party or match, a public match's host you're joining, and players you invited or who invited you. Nobody else can send anything to your game through it.

### When the automatic choice is wrong (0.5.2)

The server doesn't take your router's word for it any more:

- **A forwarded port that lets nothing in.** Before trusting your router's forward, the server sends a packet to it from another address. If nothing arrives within about a second (a firewall on your PC, a second router in front of yours), your matches go through the relay from the start. It checks again every half hour, and when your router's forwarding changes.
- **Joins that keep failing.** If your joins fail with two different hosts within ten minutes while other players got in, your games go through the relay for the rest of the session, and the overlay says so. A host that two players couldn't join, who got in elsewhere, moves the same way.
- **The launcher learns each network.** On **Automatic**, the launcher checks each network you play on (the first time, then weekly, or **Settings › Network › Check this network**) and remembers whether other players reach you directly, together with what your game found there. Where they can't, your games ask for the relay as they start. It's kept on your PC only.
- **Two PCs behind one router** can both play: the second PC is told to forward another port, and if the router still lets nothing through, its game uses HTTPS (below).

From 0.5.5:

- **Joins into one host keep failing.** If you fail twice to join a host that other players got into, your games go through the relay. So does a host three players failed to join in half an hour more often than anyone got in.
- **A move to the relay lasts.** Once your games are moved to the relay, they start there for a week on that network, instead of trying directly and failing again each session.
- **A router that forwards another port.** Some routers forward a different port from the one the game's packets leave from (a new one each session). The server checks the port the game actually uses, and relays you if that doesn't let others in.
- **The player nobody can reach.** Everyone in a match connects to everyone else, so a join can fail because of a player other than the host. The game now tells the server who it couldn't reach, and that player goes through the relay.

From 0.5.9:

- **Players at every relay, without the launcher's pick.** Your game can reach a player relayed at another relay only if it knows the network's relays. Before, it knew them only when the launcher picked a relay for you; when none answered the launcher's pings (or the game was started without the launcher), its packets to such a player were dropped and the join failed. The game now asks the server for the relays itself.
- **Moved at the first failure.** If you play directly and your game had no relays to ping when it signed in, a failed join into a player at another relay (or not being able to reach one) moves your games to the relay at once, for a week on that network, instead of after more failures. The overlay says *A join didn't work, so your games now go through the server*. If it keeps happening, choose **Always through the server** in **Settings › Network**.

### Where the game's traffic is blocked: HTTPS

Some networks (some mobile data, some workplaces) block the game's traffic (UDP) entirely. Each time you press Play, the launcher checks: if the server answers over HTTPS but the game's traffic gets nowhere, **the game sends it through the server over HTTPS (port 443) instead**, and the launcher says so. The game also switches by itself if the relay stops hearing it. It's slower than usual, so it's only used when nothing else works; the overlay's **Server** tab says *over HTTPS* when it is. **Settings › Network › Always go through HTTPS** turns it on for a connection that loses most of the game's traffic without blocking it.

### Signing in through the relay near you

On the community network everyone signs in to one matchmaking server, in Canada. On some players' routes to it the answers get lost: the game can't go online, or the launcher can't check your account. From 0.5.5, on a network with relays:

- **When the game's calls keep losing their answers**, it notices, and from the next start that network signs in through the relay near you, for a week.
- **When the server doesn't answer the launcher at all**, but the relay near you does, the launcher and the game go through the relay straight away. The launcher says *The server doesn't answer from here, but the relay near you does*.
- **Settings › Network › Always sign in through the relay near you** does it on every network.

Only the short hop to the relay crosses your provider's route; the relay passes your sign-in, the game's online services and the launcher's calls on to the matchmaking server. The overlay's **Server** tab says when the game signed in through the relay.

From 0.5.8 this goes over UDP to the relay, on the port relayed games already use, with HTTPS (port 443) kept as the fallback. Before, it went over an HTTPS connection, which some providers cut every few minutes, and each cut could cost a host their match. If UDP stops getting through, the game moves to HTTPS within a few seconds and back to UDP a minute later; an HTTPS connection that goes quiet is replaced within seconds. 0.5.8 also fixes going online through a relay failing at random (the game sat at the start for a minute, then went on without online play).

On the community network, the NAT helper and relay are the ones nearest you (Europe, North America, South America, Asia or Oceania): the launcher pings each and the game uses the nearest, by itself.

The overlay's **Server** tab (<kbd>F5</kbd>) shows which one you got, under **Other players reach you**.

All three need the server's NAT helper to hear from your game. If it doesn't, or stops, the overlay says **Other players can't reach you** at the top of the screen, with why and what to do (usually: allow the game in your firewall or antivirus). It goes away by itself once the server hears from the game again. See [The In-Game Overlay](The-In-Game-Overlay#other-players-cant-reach-you).

## Internet play settings

**Settings › Network › Internet play:**

| Mode | Use it when |
|---|---|
| **Automatic** (default) | Almost always |
| **Always through the server** | Friends can't join you even though nothing is red. Typically a firewall on your PC or a second router in front of yours. Adds a little delay |
| **LAN or VPN only** | Everyone is on one LAN or one VPN. The game advertises only your local address, as it always did |

**Open the game's port on the router (UPnP / NAT-PMP)** is on by default. Turning UPnP on in your router's settings, if it's off, is the easiest way to get direct connections.

On **Automatic**, the line under it says what the launcher knows about the network you're on (*"On this network, other players reach you directly"*, or *"through the relay: …, your games ask for it at once"*), with **Check this network** to check it again now.

**Through HTTPS › Always go through HTTPS**: off by default; see [above](#where-the-games-traffic-is-blocked-https).

## The connection test

<p align="center"><img src="images/settings-network-test.png" width="720" alt="The connection test with every part passing; How players reach this PC: Direct, router port opened"></p>

**Settings › Network › Run the test** (or **Connection test** in the Status tab). **Close the game first**: it holds ports the test needs.

| Step | Passing | If it fails |
|---|---|---|
| **Config server (port 80)** | The server answers | The server is down, or something blocks outgoing port 80 (a work or school network, say). Try another server |
| **API and account** | Your account signs in | Press **Fix everything** on the Play screen |
| **Game service sign-in** | The game service answers (UDP 21126). If you haven't played today, it may say the game itself signs in once it starts: that's fine | Something blocks outgoing UDP: a strict firewall or network. Try another network (a phone hotspot) to confirm; the game will use HTTPS there |
| **How players reach this PC** | See below | |
| **Internet play helper** | The server's helper answers (UDP 21128–21129) | Something blocks outgoing UDP to those ports: the game will go through HTTPS. Or the server doesn't have them open (tell its operator) |
| **VPN adapters** | None that could carry your matches | Names one that's on (Radmin VPN, Hamachi, ZeroTier, Tailscale, WireGuard…): turn it off while you play, or pin your network adapter (below) |
| **Game's match port (UDP 13000)** | Free | Another program holds it (or the game is running): close it |
| **Windows Firewall** | No rule keeps the game out | A rule blocks the game coming in (Windows writes one when its *Allow access* prompt is dismissed). Press **Allow the game**: after Windows asks for your permission once, the game is let in and the rules blocking it are turned off |

**How players reach this PC** can say:

| Result | Meaning | Do you need to do anything? |
|---|---|---|
| **Direct: reachable without any router set-up** | The best case | No |
| **Direct, router port opened** (with UPnP or NAT-PMP) | Your router forwards the game's port while it runs | No |
| **Through the server's relay: no router port open** | Your router didn't forward a port (UPnP off, or another PC on your network already has port 13000), so matches go through the server | No: it works, with a little more delay. Turning UPnP on in your router makes it direct |
| ⚠️ **Direct, router port opened …, but the server's packet still didn't arrive** | A firewall on this PC, or a second router in front of yours, blocks it. **Others may not be able to join you** | Set Internet play to **Always through the server** |
| ⚠️ **Direct, no router port open …: Internet play is set to LAN or VPN only** | | Only if you meant to play over a LAN or VPN |
| ⚠️ **Not tested: another program holds the game's match port** | | Close it (see **Game's match port** below) and test again |

And **Internet play helper** can say *"the router changes ports per destination, so matches go through the server's relay"*: your router has a strict (symmetric) NAT. It works, through the relay.

## VPNs

| The VPN | What happens | What to do |
|---|---|---|
| **Radmin VPN, Hamachi, ZeroTier, Tailscale** and other "virtual LAN" VPNs | They can stay installed. Each time the game starts, it uses the adapter that actually reaches the server, so other players aren't given your VPN address | Nothing. You don't need them for 5th Echelon |
| **A VPN that sends all your traffic through it** (NordVPN, Proton VPN, Mullvad, ExpressVPN, Surfshark…) | It works, but adds delay, and your matches go through the server's relay. The Status tab notes **Playing through &lt;VPN&gt;** | Turn it off while you play if you can, then **Check again** |
| **Your group's own server inside a VPN** (a Radmin network address, say) | The game plays over the VPN's adapter, since that's what reaches the server | Turn the VPN on before starting the game. To be sure, pin its adapter in **Settings › Network › Network adapter** and tick **Don't start the game without this adapter** |

## Ports

You don't need to forward anything. For reference:

| Your PC | |
|---|---|
| UDP 13000 | The game's match traffic (forwarded automatically with UPnP / NAT-PMP when possible) |

| The server (outgoing from your PC) | |
|---|---|
| TCP 80, 443 | The game's configuration, the launcher's API, and the game's traffic over HTTPS where UDP is blocked |
| TCP 8000 | Content |
| UDP 21126, 21127 | Game sign-in and service |
| UDP 21128–21129 | Internet play: your public address, and the relay |

## Still can't connect?

See [Troubleshooting](Troubleshooting#a-friend-cant-join-me-or-i-cant-join-them), and send a report from the launcher right after it happens: **Settings › Feedback › Send feedback** ([Reporting a Problem](Reporting-a-Problem)).
