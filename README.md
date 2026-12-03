# DEVYX for Minecraft 1.16.5

**A Paper 1.16.5 server with monitoring, diagnostics and thread settings, by [DEVDIH12](https://github.com/DEVDIH12).**

### [⬇ Download the latest version](https://github.com/DEVDIH12/DEVYX-1.16.5/releases/latest)

Looking for Minecraft 26.2 or 1.21.11? Those editions run **regions on several CPU threads**:
[DEVYX for 26.2](https://github.com/DEVDIH12/DEVYX) and [DEVYX for 1.21.11](https://github.com/DEVDIH12/DEVYX-1.21.11).

> **Read this first: this edition is not multi-core like the newer ones.** Minecraft 1.16.5 ticks the whole world on
> one thread, and there is no Folia for 1.16.5 to build regions on. DEVYX 1.16.5 does not change that. It gives you a
> Paper 1.16.5 server that shows what it is doing, warns early, counts plugin errors, closes the Log4Shell hole and lets
> you set its chunk threads. **Back up your worlds and try it on a copy first.**

## Contents

- [What you get](#what-you-get)
- [Compared with the other editions](#compared-with-the-other-editions)
- [How to use it](#how-to-use-it)
- [Commands](#commands)
- [Profiles and settings](#profiles-and-settings)
- [Crowd helper threads](#crowd-helper-threads-experimental)
- [How it works](#how-it-works)
- [Tests](#tests)
- [Limitations](#limitations)
- [Credits and licence](#credits-and-licence)

## What you get

| | |
|---|---|
| 🔍 **Shows everything** | `/devyx` reports TPS, tick times, worlds, CPU, memory, network and plugin errors |
| 🧩 **Counts plugin errors** | Every logged error is attributed to the plugin that caused it, including errors in its own threads |
| 🛡 **Warns early** | Deadlocks, full memory and long garbage collection pauses are logged |
| 🔒 **Log4Shell closed** | Log4j is updated from 2.11.2 to 2.17.1, so the logging hole of December 2021 is not in this file |
| 🧠 **Thread profiles** | Six profiles set the chunk loading and world generation threads from your processor |
| 🚀 **Lighter first start** | A new server starts with view distance 8, or 6 on a processor with 4 threads or fewer |
| 🔔 **Update notice** | A new version shows in red in the console with a link. Nothing is downloaded by itself |
| 🔌 **All your plugins** | Plugins for 1.16.5 run exactly as on Paper. There is no compatibility mode, because none is needed |
| ⚙ **Your choice** | Every DEVYX setting is in one file, `config/devyx.yml` |

## Compared with the other editions

| | 1.16.5 (this) | 1.21.11 | 26.2 |
|---|---|---|---|
| Several regions tick at the same time | **no** | yes | yes |
| `/devyx` commands | 12 | 12 | 12 |
| Thread profiles | 6 (chunk threads) | 6 | 6 |
| Chunk threads change while running | no | yes | yes |
| Plugin compatibility mode | not needed | yes | yes |
| Plugins create worlds and scoreboards while running | as on Paper | yes | yes |
| Crowd helper threads | optional, off | optional | optional |
| Simulation distance | does not exist in 1.16.5 | yes | yes |
| Java to run | 8 to 16 | 21 | 25 |

## How to use it

1. Install **Java 8, 11 or 16**. Paper 1.16.5 refuses to start on Java 17 or newer. Java 8 is the one tested here.
2. Download `devyx-server.jar` from [Releases](https://github.com/DEVDIH12/DEVYX-1.16.5/releases/latest) into an empty
   folder.
3. Run:

```
java -Xms4G -Xmx8G -jar devyx-server.jar --nogui
```

4. The server stops and creates `eula.txt`. Read the [Minecraft EULA](https://aka.ms/MinecraftEULA), set `eula=true`
   and run the same command again.
5. Join with Minecraft 1.16.5.

The first start needs internet access (Mojang's server file is downloaded). Put plugins in `plugins/` as usual.

To update, stop the server, **back up**, replace the JAR and start again. `config/devyx.yml` keeps its values.

## Commands

For the console and operators (permission `devyx.command`).

| Command | Shows |
|---|---|
| `/devyx` or `/devyx status` | players, worlds, lowest TPS, server tick, CPU, memory |
| `/devyx version` | version, author and update status |
| `/devyx cpu` | processor cores and load |
| `/devyx threads` | chunk and helper thread counts, CPU use per thread group |
| `/devyx regions` | every world with its chunks, players and entities (1.16.5 has no regions) |
| `/devyx chunks` | loaded chunks and the CPU use of the chunk threads |
| `/devyx memory` | memory use and garbage collection pauses |
| `/devyx network` | connections, latency and packet rates |
| `/devyx profiler` | average, p95, p99 and maximum tick time over one minute |
| `/devyx plugins` | plugins that caused errors, with their counts |
| `/devyx diagnostics` | writes a full report to `devyx-reports/` (check it before sharing) |
| `/devyx optimize` | advice from current measurements; changes nothing |

## Profiles and settings

`config/devyx.yml` is created on the first start. Restart after editing.

```yaml
profile: BALANCED
cpu:
  reserved-cores: 1
  max-chunk-workers: auto
threads:
  chunk-workers: auto
  helpers: auto
monitor:
  interval-seconds: 2
watchdog:
  heap-warn-percent: 85
  gc-pause-warn-millis: 500
  deadlock-detection: true
updates:
  check: true
experimental:
  parallel-push: false
```

DEVYX counts your physical cores and keeps one free (*core budget* = cores - 1). A profile shares that budget between
**chunk threads** (Paper's async chunk loading and the world generation pool) and **helper threads** (used only by the
crowd helper). A count set in `paper.yml` (`settings.async-chunks.threads`) always wins,
and `-Dpaper.maxChunkThreads` is never exceeded.

Example for a processor with 6 cores:

| Profile | Chunk threads | Helper threads | Use it for |
|---|---|---|---|
| `BALANCED` (default) | 5 (never below Paper's own count) | 2 | most servers |
| `PERFORMANCE` | 2 | 3 | servers with spare cores for plugins |
| `CHUNK_GENERATION` | 3 | 2 | exploring and pre-generating |
| `HIGH_PLAYER_COUNT` | 1 | 4 | many players, little new terrain |
| `LOW_MEMORY` | 2 | 1 | small computers |
| `CUSTOM` | your `threads.chunk-workers` | your `threads.helpers` | your own numbers |

On most processors `BALANCED` gives the same chunk thread count as plain Paper 1.16.5: Paper already uses a generous
default here. The profiles are for lowering or choosing the numbers, not for a speed-up.

## Crowd helper threads (experimental)

`experimental.parallel-push` lets helper threads look up which mobs and players each mob pushes before the server
thread moves anything, in worlds with 200 or more living entities. The server thread still applies every change.

**It is off by default because it gave no clear gain here.** With 2,000 test cows in one place the tick time was about
27 ms without it and 27 to 30 ms with it, in two runs each. In a check run, 177 of 1.37 million pushes were noticed one
tick late or missed. Try it on your own server if you like; set it to `false` again if the server lags or mobs act
oddly.

## How it works

- **Monitor:** one background thread samples TPS, tick times, CPU, memory and thread use every 2 seconds. It never
  touches the world.
- **Watchdog:** it logs deadlocked threads (with stack traces), memory that stays full after garbage collection and
  long garbage collection pauses.
- **Plugin errors:** a log filter looks at every logged exception and finds the plugin whose classes are in its stack
  trace. Errors that a plugin catches itself are not counted, and no errors does not prove a plugin is safe.
- **Chunk threads:** the profile replaces the default of Paper's async chunk loading and the world generation pool
  when you have not set them yourself.
- **Update check:** at startup DEVYX asks GitHub once for the latest release. It never downloads anything.

## Tests

Checked for 0.3.1 on Windows 10, Java 8: 26 unit tests, server start with all `/devyx` commands, and the fixes listed
in the release notes.

Checked for 0.3.0 on Windows 10, Intel Core i5-8500, Java 8, and not repeated for 0.3.1:

- All 6 profiles, and a count set in `paper.yml`: thread counts as expected
- A first start: view distance 8, and 6 when the server sees two processors
- A crowd of 2,000 test cows, checked against the normal lookup: no errors

**Not tested:** real players, third-party plugins, Linux, Java 11 or 16, long running servers. There are no speed
benchmarks for this edition.

## Limitations

- Everything is ticked on one thread. DEVYX 1.16.5 cannot spread one world over several cores.
- The base is Paper 1.16.5 from June 2021. Later fixes of Paper's 1.16.5 branch are not included, except Log4j.
- Paper 1.16.5 is old: Mojang and PaperMC no longer support it. Use a newer edition if you can.
- It needs Java 8 to 16.

## Credits and licence

DEVYX is developed by [DEVDIH12](https://github.com/DEVDIH12). It is built on [Paper](https://github.com/PaperMC/Paper)
by PaperMC and their contributors, which includes work from Spigot and CraftBukkit.

DEVYX is licensed under the **GNU General Public License v3.0** (see `LICENSE`). The source of each release is attached
to it as `devyx-source.zip`: the DEVYX patch, the tool that applies Paper's patches, and the build steps. It does not
contain Mojang's code; the build downloads and prepares it.

DEVYX is not affiliated with PaperMC, Mojang or Microsoft.
