# Central Core (Server)

The server is the brain of the system. It should run 24/7 (a Chunk Loader is recommended).

## Installation
1. Place an **Advanced Computer** and a **Modem** (Wireless or Ender).
2. Download the servers file from downloader.
3. Enter a unique **Network ID** upon first launch.
   * *All clients must know this ID to connect to your network.*

## Console Commands
Database management is done directly from the server keyboard:

| Command | Description | Example |
| :--- | :--- | :--- |
| `mksq <Name>` | **Make Squad**. Create a new squad. | `mksq ALPHA` |
| `rmsq <Name>` | **Remove Squad**. Delete a squad. | `rmsq BRAVO` |
| `add` | Add User Wizard. Prompts for ID, Password, Rank, and Role. | `add` |
| `del <ID>` | Delete a user. | `del J1` |
| `list` | Show a list of all soldiers and squads. | `list` |

> **Tip:** Create a `HQ` or `COMMAND` squad for high-ranking leadership.