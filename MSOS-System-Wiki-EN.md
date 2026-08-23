---

# MSOS System

MSOS (Military Support Operating System) is a suite of programs for ComputerCraft/CC:Tweaked designed for military and tactical coordination within a Minecraft server. The system is built around a central server that stores users, verifies roles, receives messages, and broadcasts data to clients.

## Requirements

* ComputerCraft or CC:Tweaked.
* Computer or Advanced Computer for the server.
* Wireless Modem on the server and all clients.
* HTTP API must be enabled in the mod config so `wget` can download files.
* Pocket Computer is required for PDAs/handhelds.
* Speaker can be connected for sound notifications.
* For rocket nodes, a compatible peripheral controller recognized as `siloController` is required.

## Quick Installation

Open the ComputerCraft terminal and run:

```lua
wget run https://raw.githubusercontent.com/ZonaCZO/Military-system/main/install/install.lua

```

The installer will prompt you with a menu:

```text
1 - Command PC (HQ / MSOS)
2 - Central Server (Core)

```

After installation, a `startup.lua` script is automatically generated to launch the corresponding part of the system upon reboot.

## System Diagram

```text
Central Server
  |
  | rednet protocol: Network ID
  | optional RC4 key: Encryption Key
  |
  +-- General Terminal
  +-- Commander Tablet
  +-- PDA / Soldier OS
  +-- Front Browser
  +-- Plan Browser
  +-- Radar
  +-- Rocket Command Center
  +-- Tactical Nodes

```

## Central Server

The server is installed via option `2 - Central Server (Core)`.

Main file after installation:

```text
server.lua

```

Server modules:

```text
server/modules/auth.lua
server/modules/storage.lua
server/modules/fronts.lua
server/modules/map.lua
server/modules/archive.lua

```

On the first launch, the server asks for:

* **Network ID** - the rednet protocol name. It must be identical across all clients.
* **Encryption Key** - the RC4 key. If left blank or set to `none`, encryption is effectively disabled.

The server registers on rednet as:

```text
central_core

```

Clients locate the server via:

```lua
rednet.lookup(PROTOCOL, "central_core")

```

## Server Admin Console

The server features a local admin console:

| Command | Arguments | Purpose |
| --- | --- | --- |
| `mksq` | `<name>` | Create a squad, e.g., `ALPHA`. |
| `rmsq` | `<name>` | Delete a squad. |
| `add` | none | Launch the user creation wizard. |
| `del` | `<ID>` | Delete a user. |
| `list` | none | Show the list of users. |

When creating a user, you specify:

* ID
* Password
* Squad
* Rank
* Name
* Nation
* Role

## Roles

| Role | Power Level | Capabilities |
| --- | --- | --- |
| `soldier` | 1 | Basic access, can send reports to their squad via PDA. |
| `commander` | 2 | Access to commander chat, squad commands, map markers, and operations plans. |
| `general` | 3 | High command access, CMD channel, archives, and global commands. |

Role verification is handled by the module:

```text
server/modules/auth.lua

```

## Server Data

The server stores data in the `data` directory:

```text
data/users/
data/squads.lua
data/archive/plans/
data/archive/logs/
data/map/fronts/
data/map/sectors/

```

Files are saved as Lua tables using `textutils.serialize`.

## MSOS Launcher

The client system is installed via option `1 - Command PC (HQ / MSOS)`.

Main file:

```text
system.lua

```

After installation, the following folders are created:

```text
pr/
sys/
sys/icon/
startup/

```

`system.lua` scans for programs in `pr/` and displays them in a graphical launcher. Icons are fetched from:

```text
sys/icon/

```

Main tabs:

* **HOME** - list of installed programs.
* **STORE** - download additional programs over the network.

## Command Programs

| Installed File | Source | Purpose |
| --- | --- | --- |
| `pr/general.lua` | `server/general.lua` | General / High Command terminal. |
| `pr/commander.lua` | `server/leader.lua` | Squad Commander tablet. |
| `pr/front_browser.lua` | `system/front_browser.lua` | Strategic fronts viewer. |
| `pr/plan_browser.lua` | `system/plan_browser.lua` | Operations plans manager. |
| `pr/radar.lua` | `system/radar.lua` | Tactical map/radar for the front. |
| `pr/rocket.lua` | `ballistix/nuke_center.lua` | Control center for rocket nodes. |
| `pr/burn.lua` | `data/burn.lua` | Write data to physical media. |
| `pr/deaddrop.lua` | `data/deaddrop.lua` | Exchange encrypted messages via physical media. |
| `pr/pda.lua` | `install/pda_patcher.lua` | PDA system installer for soldiers. |

## General Terminal

`general.lua` is designed for users with the `general` role.

Main tabs:

* **WAR ROOM** - command chat.
* **LIVE FEED** - global message stream across all squads.
* **INTEL** - request archived logs.
* **CONTROL** - management and control panel.

Via INTEL, you can query specific channels, for example:

```text
CMD
SQD_ALPHA

```

## Commander Tablet

`commander.lua` is designed for the `commander` role and above.

Main tabs:

* **SQUAD** - own squad chat.
* **CMD CHAT** - communication with high command.
* **PROFILE** - user data.

A commander can:

* Send messages to their assigned squad.
* Communicate in the secure command channel.
* Update squad objectives.
* Place tactical markers on the front map.

## PDA / Soldier OS

The PDA OS is installed via:

```text
pr/pda.lua

```

`pda_patcher.lua` downloads the following files:

```text
tracker.lua
Soldier.lua
PDAOS.lua

```

If a Disk Drive is nearby, the utility can burn the PDA files directly to a floppy disk or Pocket Computer. If no Disk Drive is found, the installation proceeds on the current device.

The PDA startup routine executes:

```lua
shell.run("bg tracker.lua")
shell.run("PDAOS.lua")

```

## Map, Fronts, and Plans

Fronts are stored in:

```text
data/map/fronts/

```

Operations plans are stored in:

```text
data/archive/plans/

```

Chat logs are archived in:

```text
data/archive/logs/

```

Main network packets:

| Packet Type | Purpose |
| --- | --- |
| `FRONT_LIST` | Get a list of active fronts. |
| `FRONT_GET` | Get details for a single front. |
| `PLAN_LIST` | Get a list of operations plans. |
| `PLAN_GET` | Get details for a specific plan. |
| `PLAN_SAVE` | Save/update a plan. |
| `MAP_FRONT_GET` | Get a snapshot of a front's tactical map. |
| `MAP_ADD_MARKER` | Add a new marker to a front. |

## Radar and Rocket Nodes

The `main` branch includes a rocket and radar subsystem:

```text
ballistix/nuke_center.lua
ballistix/node.lua
system/radar.lua

```

`nuke_center.lua` displays active nodes and authorizes launch sequences.

`node.lua` runs on dedicated node computers. On first launch, you select the node type:

1. `SILO`
2. `ABM`
3. `RADAR`

Nodes periodically send a `NODE_SYNC` packet to the server. A radar node will broadcast a `RADAR_ALERT` when triggered by a redstone signal.

Important packets:

| Packet Type | Purpose |
| --- | --- |
| `NODE_SYNC` | Synchronize node telemetry/state. |
| `GET_NODES` | Request a list of all active nodes. |
| `RADAR_ALERT` | Incoming threat alert from a radar node. |
| `SILO_FIRE_CMD` | Remote launch command targeting a specific node. |

## Network Settings

Clients and the server rely on the following configuration file:

```text
.net_config.txt

```

Typically, the first line is the `Network ID` and the second line is the `Encryption Key`.

**If a client cannot see the server:**

1. Verify the Central Server is powered on and running.
2. Verify a Wireless Modem is attached and opened.
3. Verify the Network ID is identical across devices.
4. Verify the Encryption Key matches perfectly.
5. Ensure the server is located within a loaded chunk.

## Security

The system utilizes an RC4-like stream cipher written in Lua. While this is sufficient for in-game network message masking, it is *not* a modern cryptographic standard.

User passwords are saved on the server inside profile files. Because of this, the server computer must be kept in a physically secure, restricted location in-game.

## Common Issues

### Client says "Server Offline" or "Server Unreachable"

Check the server status, verify the Wireless Modem is attached, and double-check that the Network ID and Encryption Key match exactly.

### Login fails with "insufficient role"

The user is attempting to access a program above their clearance level. For example, a `soldier` cannot log into the `COMMANDER` tablet.

### Icons are colored squares

The `.nfp` icons failed to download into the `sys/icon/` directory. Run the installer again or fetch the icons manually.

### PDA does not launch the tracker

Ensure that `tracker.lua` and `startup.lua` are in the same directory as `PDAOS.lua`. The `startup.lua` file must contain the command:

```lua
shell.run("bg tracker.lua")

```

### Rocket Command Center does not see nodes

Ensure that `ballistix/node.lua` is actively running on a separate computer, the Network ID/Encryption Keys match the Central Server, and the node is successfully transmitting `NODE_SYNC` packets.

## Recommended Startup Sequence

1. Install and boot the Central Server.
2. Create squads in the admin console using the `mksq` command.
3. Register users using the `add` command.
4. Install the Command PC / MSOS on client terminals.
5. Log in using `general.lua` or `commander.lua`.
6. Install the PDA OS for soldiers using `pda.lua`.
7. Deploy and launch radar or rocket nodes as necessary.