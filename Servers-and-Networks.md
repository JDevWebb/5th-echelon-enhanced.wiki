# Servers and Networks

## Servers and networks, in short

- **A server** is where you sign in and find matches. Matches themselves run between the players' games; the server introduces you, and relays a match when a router can't be reached.
- **A network** is a group of servers that share friends, names and a server list, through a **coordinator**. You can type a network's address wherever you'd type a server's: the launcher then pings every server in it and puts you on the best one.
- **Matches stay on one server.** Two friends on different servers of a network see each other, but play together only on the same server. That's why, from 0.5.0, the community network is **one server** that everyone signs in to.
- **A relay** carries matches for players whose router can't be reached, and hands each game its public address. On the community network there's one near each region's players; the launcher pings them and the game uses the nearest, by itself.

## The community network

A free public server anyone can play on. It's the launcher's default: you don't need to type anything.

| | |
|---|---|
| **Address** | `scbl.jdevwebb.net` |
| **Matchmaking** | One server for everyone, in Beauharnois, Canada: accounts, friends, invites and every search, so players from every region find each other |
| **Relays** | Europe (Falkenstein, Germany), North America (Beauharnois, Canada, and Silicon Valley, United States), South America (Santiago, Chile), Asia (Singapore) and Oceania (Sydney, Australia); the game uses the nearest |
| **Friend lists** | Friends only |

Matches still run between the players' games, so a match between players in the same region stays as quick as before; the matchmaking server only introduces you, which doesn't need a low ping.

**Played on the community network before 0.5.0?** Its regional servers (Europe, North America, Oceania) became one in 0.5.0's update window. Your account moved with you, with your name, friends, blocks and stats, and the launcher switches you over by itself the first time it starts after the move.

The community network is a service the project's maintainer runs with this software. It's free and comes with no guarantee: it can be down, reset or shut down at any time. The [community servers list](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/community-servers.md) also lists public servers run by others.

## Switching servers

<p align="center"><img src="images/play-menu.png" width="720" alt="The server menu: a network's servers with ping and players online, best first"></p>

On a network of several servers (a group's own, say), click the **server card** on the Play screen. The menu lists the network's servers, best first: the lowest ping, and among servers within 15 ms of it, the busiest. Pick one and you're moved there at once, with the same name and friends; if you've never played there, an account is made for you.

Quit the game before switching.

### Which server should I pick?

On the community network there's nothing to pick: everyone is on the one server. On another network, the one with the lowest ping, unless your friends are on another: you need to be on the **same server** to play together. A friend on another server shows on the Friends page with **Switch server**.

## A server of your own, or another group's

<p align="center"><img src="images/servers.png" width="720" alt="The Servers screen"></p>

On the **Servers** screen:

- **Use another network:** type a group's network address (e.g. `play.mygroup.org`) and press **Look it up**. Its servers then fill the server menu. A network address must work over HTTPS. **Back to the community network** switches back.
- **A server of your own:** type a server's name or IP address and press **Connect**. Your friends and stats on the network stay there, and the server menu takes you back. **Recent** remembers your last five.
- **On your network:** **Find on my network** looks for a server on your local network, e.g. at a LAN party.

A server's name can be at most 27 characters (the game's own limit). For a longer one, use its IP address.

On a server outside the community network, the server card's caption says who runs it: **Self-hosted** for a server on no network (run by whoever hosts it: fine for your own or a friend's server), or the other network's name (run by its admins).

## When the coordinator is down

If the network's coordinator can't be reached, the launcher uses the last server list it saw, and knows the community server, so you can still sign in. Matches and sign-ins on each server carry on as normal; friends on other servers, the server list and new name reservations wait until it's back.

A network can also keep a **standby coordinator** on each of its servers: when the coordinator's machine is down for a few minutes, the next server in line takes over, under the same address, so launchers and servers don't notice the move.

## When a server updates

Servers in a network update themselves when a new release comes out: one server first, then the rest (on the community network, the relays one at a time, then the matchmaking server). While that happens, a notice under the launch bar says when your server updates and is back, in your own time zone; you can keep playing until then. On a network of several servers, the launcher offers one that's already on the new release while yours restarts.

If you see the overlay's *Lost the 5th Echelon server* banner during a match, it's usually a server restarting: it reconnects by itself.

## When a server goes down for maintenance

Admins book maintenance ahead of time, for one server or the whole network. The launcher says when, for how long and why, in your own time, from the day it happens (or 12 hours before); from 30 minutes before, on a network of several servers, it offers the nearest one that stays up, and while yours is down, **Play** waits. The game warns you 10 minutes before. While the whole network is down for maintenance, friends on other servers, the server list and new names pause, and your games carry on. See [The Launcher › Maintenance](The-Launcher#maintenance).

## Running your own

See [Hosting a Server](Hosting-a-Server) for one server, and [Running a Network](Running-a-Network) for several sharing friends. The community network itself takes no outside servers: run your own network instead, with your own coordinator.
