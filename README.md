# GProfiler

An in-game profiler for Garry's Mod that measures hooks, net messages, functions, timers, database queries and more on both the server and the client.

> This is the Project: Resilience fork of [GProfiler](https://github.com/ZARP-Gaming/GProfiler) by [ZARP-Gaming](https://github.com/ZARP-Gaming). All credit for the original work goes to them. For the original version, and to support its author, visit the [upstream repository](https://github.com/ZARP-Gaming/GProfiler).

## What this fork changes

The fork adapts GProfiler to Marauth, the framework behind Project: Resilience. Several of the changes also help on any server.

- **Network profiler: one row per logical message.** Net strings listed in `GProfiler.Config.NetMultiplexers` carry many messages under one name. Each message they carry now gets its own row instead of one shared `marauth.net.msg` row.
- **Network profiler: real cost on the wire.** A broadcast is charged for every client it reaches. New columns show the wire total and the heaviest frame (**Wire (Total)**, **Peak / Frame**).
- **Network profiler: senders and arguments.** For messages sent through Marauth's `marauth.net` library, selecting a message lists the code that sent it and breaks its largest payload down by argument.
- **Network profiler: split by argument.** Marauth messages listed in `GProfiler.Config.NetDetail` are split by one of their arguments, for both sent and received traffic. By default `entity.syncvar` shows one row per variable.
- **Hook profiler: real owners.** Marauth module and schema hooks all run through one dispatcher in `marauth.util:AttachHooks`. They now show their owner and their real handler instead of the dispatcher.
- **Hook profiler: By Module.** A **By Module** list adds up the hooks, calls and time of each owner.
- **Hook profiler: gamemode functions.** `GM:` functions are timed as well as hooks.
- **Spike Frames.** While the Hooks or Network profiler runs, any frame that crosses the limits in `sh_config.lua` is logged with the hooks and net messages that ran in it. A spike with nothing listed points away from hooks and net messages, towards timers, physics, garbage collection or the engine.
- **Results of any size.** Hook, network and spike results are compressed and sent in chunks, so a busy server no longer overflows a single net message.
- **Safer hook wrapping.** Hook priorities from Srlion's hook library survive profiling. Hooks added under an entity or panel are no longer dropped.

## Features

GProfiler opens as a menu with an overview tab and one tab per profiler. Most profilers can run on the server or the client.

### Overview

<p align="center">
	<img src=".github/images/overview.png" alt="Overview tab" width="800">
</p>

### Hook profiler

Times every hook call and shows its count, total, average and longest time.

<p align="center">
	<img src=".github/images/hooks.png" alt="Hook profiler" width="800">
</p>

### Network profiler

Lists sent and received net messages with their count, size and time.

<p align="center">
	<img src=".github/images/network.png" alt="Network profiler" width="800">
</p>

### Function profiler

Times individual Lua functions.

<p align="center">
	<img src=".github/images/functions.png" alt="Function profiler" width="800">
</p>

- **Call graph:** select a result to see the call tree of a single invocation. It shows which functions it called, in order, with each child's time and share of the parent. The call graph is experimental and may return incomplete results or none at all.
- **Focus:** limit the results to a list of functions and discard everything else.

### Commands profiler

<p align="center">
	<img src=".github/images/commands.png" alt="Commands profiler" width="800">
</p>

### Timer profiler

<p align="center">
	<img src=".github/images/timers.png" alt="Timer profiler" width="800">
</p>

### Entity variables profiler

<p align="center">
	<img src=".github/images/entvars.png" alt="Entity variables profiler" width="800">
</p>

### Network variables profiler

<p align="center">
	<img src=".github/images/netvars.png" alt="Network variables profiler" width="800">
</p>

### Database profiler

Supports MySQLOO, tmysql4, Goobie MySQL 3 and 4, and SQLite.

<p align="center">
	<img src=".github/images/database.png" alt="Database profiler" width="800">
</p>

- **EXPLAIN** shows how the database executes a query: the execution plan, index usage, table scans and other factors.
- **PROFILE** gives a step-by-step breakdown of what the server did and how long each step took.

Both are only available for MySQL databases. All of their data comes from MySQL.

### File I/O profiler

<p align="center">
	<img src=".github/images/fileio.png" alt="File I/O profiler" width="800">
</p>

### JIT profiler

Samples the LuaJIT virtual machine to show where time is spent.

<p align="center">
	<img src=".github/images/jitprofiler.png" alt="JIT profiler" width="800">
</p>

The JIT profiler needs the `gprofiler` binary module. Without it, every other profiler still works. See [Installation](#installation).

### Auto profile

Server-side profilers can be armed to start on the next server load, after the gamemode loads, or when the first player joins. The setting is used once and then cleared.

## Installation

1. Clone the repository into your server's `addons` folder:

   ```sh
   cd garrysmod/addons
   git clone https://github.com/Project-Marauth/GProfiler.git gprofiler
   ```

   The addon is the `lua/`, `materials/` and `resource/` folders.

2. Open `garrysmod/addons/gprofiler/lua/gprofiler/sh_config.lua` and replace the shipped entry in `GProfiler.Config.AllowedSteamIDs` with your own SteamID64. See [Configuration](#configuration).

3. Optional, for the JIT profiler: download `gmsv_gprofiler_win64.dll` and `gmcl_gprofiler_win64.dll` from the [upstream releases](https://github.com/ZARP-Gaming/GProfiler/releases). Put them in `garrysmod/lua/bin/` on the server and on each client that needs client-side JIT profiling. Take only the DLL files: the release archive there contains upstream's Lua, not this fork. The module is only built for 64-bit Windows. Its source is in [`module/`](./module).

4. The addon does not add its materials or font to client downloads. If you want the menu icons and the Inter font to show for clients, serve `materials/` and `resource/` through your usual content method.

5. Restart the server.

## Configuration

All settings live in [`lua/gprofiler/sh_config.lua`](./lua/gprofiler/sh_config.lua).

### Access

A player can use GProfiler if any of these is true, checked in this order:

- The server is running with `sv_lan 1`.
- The request comes from the server console.
- A `GProfiler.Access.CanAccess` hook returns `true` for the player.
- `GProfiler.Config.AllowSuperAdmin` is `true` and the player is a superadmin.
- The player's SteamID64 or SteamID is in `GProfiler.Config.AllowedSteamIDs`.
- The first supported admin mod found grants the `gprofiler` privilege. They are checked in this order: FAdmin, ULX, sAdmin, xAdmin, SAM, then any CAMI-compatible mod.

```lua
GProfiler.Config.AllowedSteamIDs = {
	["76561198000000000"] = true
}
```

### Other settings

| Setting | Purpose |
| --- | --- |
| `Language` | Menu language. Only `english` is available. |
| `LOG_DEBUG`, `LOG_INFO`, `LOG_WARNING`, `LOG_ERROR`, `LOG_LOAD` | Turn each console log level on or off. |
| `UseExpressNetworking`, `ExpressMinimumResults` | Settings for [gm_express](https://github.com/CFC-Servers/gm_express). They currently have no effect: gm_express support is switched off in the code (`GProfiler.ExpressAvailable` always returns `false`). |
| `NetMultiplexers` | Net strings that carry many logical messages. The first string written to one is treated as the real message name. |
| `NetDetail` | Logical messages split into one row per value of an argument, as `{ [name] = argument index }`. |
| `SpikeFrameTime` | Frame time, in seconds, that counts as a spike. Set separately for `Server` and `Client`. |
| `SpikeLuaTime` | Tracked Lua time per frame, in seconds, that counts as a spike. |
| `SpikeWireBytes` | Net traffic per frame, in bytes and counted per recipient, that counts as a spike. |
| `SpikeEntryTime` | Hook calls faster than this, in seconds, are left out of the spike log. |
| `SpikeLogSize` | Spikes kept per run. The oldest are dropped first. |
| `SpikeEntries` | Offenders kept per spike. |
| `MenuCommands` | Chat command, console command and close key for the menu. Set any of them to `false` to turn it off. |

## Usage

- Open the menu with `!gprofiler` in chat or `gprofiler` in the console.
- Close it with F4.
- Pick a profiler tab, choose the server or client realm, and start profiling.

## Credits

- [ZARP-Gaming](https://github.com/ZARP-Gaming) and [Callum](https://github.com/callumok2004), the original author of GProfiler. See the [upstream repository](https://github.com/ZARP-Gaming/GProfiler).
- RNDX by [Srlion](https://github.com/Srlion), bundled in [`lua/gprofiler/modules/external/cl_rndx.lua`](./lua/gprofiler/modules/external/cl_rndx.lua) under the MIT licence in its header.
- The Inter typeface, bundled in [`resource/fonts`](./resource/fonts).
- [garrysmod_common](https://github.com/danielga/garrysmod_common), used to build the binary module.

## Licence

GProfiler is licensed under the [GNU General Public License v3.0](./LICENSE). This fork is distributed under the same licence.
