# Coming from 5th Echelon

Used the original [5th Echelon](https://github.com/unixoide/5th-echelon) launcher? Switch to this one. **You don't need to uninstall anything first.**

## What happens when you switch

| | |
|---|---|
| **The client** | The launcher replaces the old 5th Echelon DLL with its own. The game's original file stays kept as `uplay_r1_loader.orig.dll`, as before |
| **Your saves** | Carry over: the same saves in `%APPDATA%\5th-Echelon\Saves` |
| **Your old settings** | Set aside, not used. The old launcher's `uplay.toml` (its servers, accounts, network adapter and switches) is kept as `uplay.toml.old` in the game folder, and the launcher starts from its own settings with the setup screen. Kept: your DirectX choice and a save folder you chose |
| **Your old accounts** | Not needed. Choose a server and press **Connect**: the launcher makes you an account there with your new [identity](Your-Account-and-Identity). Old usernames and passwords aren't used |
| **Radmin VPN, Hamachi and the like** | Can stay installed, and don't need to be on: the community servers need no VPN |

The launcher says so the first time: *"Settings from an earlier 5th Echelon were set aside (kept as uplay.toml.old in the game folder); this launcher starts from its own."*

## Use one launcher

Both launchers keep their settings in `uplay.toml` in the game folder, and each resets the other's. Switching back and forth loses your settings each time. Pick this one, and delete or ignore the old launcher.

The game loads one online DLL, and each launcher installs its own: this one puts its client back every time it starts. Start the game from this launcher's **Play** button.

## What's different

- **No VPN or port forwarding:** see [Playing Over the Internet](Playing-Over-the-Internet).
- **No username or password:** your identity signs you in.
- **Real friend lists** and blocking, in the overlay (<kbd>F5</kbd>): see [Friends and Invites](Friends-and-Invites).
- **Invites into private matches.**
- **A network of servers** that share friends and names, and a menu to switch between them.
- **The network adapter is chosen for you** each time the game starts. The old adapter pin didn't work: it saved a value that never matched an adapter.
- **Updates itself**, from signed releases.

The full list is in the README: [What's new since 5th Echelon](https://github.com/JDevWebb/5th-echelon-enhanced#whats-new-since-5th-echelon).

## Your own server

A server running the original 5th Echelon still works for players, but this launcher needs features it lacks: it says *"&lt;server&gt; can't find accounts by player identity, which this launcher needs."* Ask its operator to switch it to 5th Echelon Enhanced: [Hosting a Server](Hosting-a-Server).
