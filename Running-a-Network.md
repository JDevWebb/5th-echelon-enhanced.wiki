# Running a Network

A **network** is a group of servers that share friends through a **coordinator**: a small service one person runs for the group. The community network (`play.scbl.jdevwebb.net`) is one; you can run your own for your community, completely independent of it.

> **Note:** The community network takes no outside servers: it's run by the project's maintainers only. Run a network of your own instead; it gets everything below.

## What a coordinator gives you

- **Shared friends and blocks:** friends on one server are friends on every server of the network.
- **One name per player:** each name belongs to one player across all your servers.
- **A server directory:** players type your network's address (e.g. `play.example.com`), the launcher pings every server and sets them up on the best, and its server menu switches between them in one click.
- **Friends on other servers:** the launcher and overlay show where friends are playing.
- **Global stats and leaderboards** across the network.
- **Automatic updates:** each signed release is rolled out to your servers, one first, then the rest.
- **An admin UI:** players and where they are, what's being played, load, bandwidth, matches, players' reports, alerts to Discord or Slack, and the update rollout.
- **Failover (optional):** a standby coordinator on each server, which takes over when the coordinator's machine goes down.

The full reference: [docs/friends.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/friends.md) (what the coordinator knows and trusts) and [docs/operations.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/operations.md) (updates, metrics, the admin UI).

## Shapes

| Shape | Machines | For |
|---|---|---|
| **Server and coordinator together** | 1 | The first server of a group; others can join later |
| **Join a group** | 1 per server | Each further server |
| **Coordinator on its own** | 1, plus the servers | A group with no "main" server |

**Give the group one address.** Hand out the coordinator's name (`play.example.com`) and give each server a regional one (`eu.example.com`, `oceania.example.com`). The community network does exactly this.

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

### The join token

**Anyone with the join token can add a server to your network, and a member server can change friendships and blocks between players on it.** Give it only to people you trust, over a private channel, never in a public issue or chat.

```sh
sudo bash install-server.sh --rotate-join-token   # a new one; servers that already joined keep working
```

To remove a server, run `remove-server` with its id (in the directory and in that server's `server-id.txt`), then rotate the token. See [docs/deploying.md › The join token](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/deploying.md#the-join-token).

## Updates

Servers in a network update themselves:
1. The coordinator checks GitHub every 10 minutes for a release signed with the release key. Unsigned releases are never rolled out.
2. **One server goes first** (the quietest): it must run the release and keep reporting for 10 minutes, or the rollout halts.
3. **The rest follow** when they have no players on, and by two hours into the stage at the latest.
4. Each machine's updater checks the signature again, keeps the previous release, and **puts it back** if the new one doesn't come back healthy.

Players' launchers show when their server updates, in their own time zone. Admins can pause, pin, halt or roll back in the admin UI. A server that doesn't install updates (`--no-auto-update`), or still runs an old release a day after a rollout, leaves the directory.

## Backups and failover

**Back up the databases off the machine:** write `/etc/5th-echelon/backup.env` with the bucket keys and run the installer again. Each database streams live to Cloudflare R2 (seconds behind, a week of history), with a daily archive to Backblaze B2. Guide: [docs/backups.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/backups.md).

**Failover** keeps the network going when the coordinator's machine is down. Each game server runs a standby coordinator; when the coordinator has been unreachable for 3 minutes, the next server in line checks the others can't reach it either, restores it from its live backup, and takes over its name. Matches and sign-ins on each server carry on throughout.

It needs:
- every server on 0.4.2 or newer, with the API over HTTPS;
- backups (above) on every server, to the same R2 bucket;
- the coordinator's name **proxied** through Cloudflare, with an Origin certificate on every server, and a Cloudflare API token that can edit the zone's DNS (`/etc/5th-echelon/standby.env`);
- `--standby NAME=HOST,...` on each server, listing the group in the order they take over.

```sh
sudo /opt/5th-echelon/coordinator standby --status      # where the coordinator runs, and who'd take over
sudo /opt/5th-echelon/coordinator standby --take-over   # move the coordinator to this server
```

A replaced server stands down when it's back; moving the coordinator home is your choice. Guide, with a drill to test it: [docs/failover.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/failover.md).

## The admin UI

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

### Players' reports

Reports players send from their launcher (**Settings › Feedback**) arrive in the admin UI's **Reports**, with their logs (redacted on their PC) and the server's own log lines about that player, and can be posted to your alert chat. **Sessions** shows each player's time on the servers and what went wrong (refused sign-ins, failed joins, dropped matches, and reports the server refused, with why). Each joined room shows both players' ping to the server and whether the relay carried their traffic; **Relayed round trip** gives what the relay costs relayed players, over the period.

## Privacy

The admin UI shows counts and cities, never players' addresses. Players' launchers report their ping to each server, from which only the city is noted. Player activity sent to the coordinator uses anonymised ids. The details: [docs/operations.md › Privacy](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/operations.md#privacy).

## Listing your network

Public servers and networks can be listed in [docs/community-servers.md](https://github.com/JDevWebb/5th-echelon-enhanced/blob/main/docs/community-servers.md) with a pull request: one row, with an address players can type.
