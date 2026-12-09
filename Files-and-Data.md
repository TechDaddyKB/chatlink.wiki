# Files and Data

**In short:** settings, the bits queue and your lifetime stats are in `config/chatlink/` in your
game folder; each world keeps its own ChatLink data in `<world>/chatlink/run.json`.

---

## Where is my "game folder"?

It's the folder that holds `mods`, `config`, `saves` and `logs`. With the official launcher it's
`.minecraft` (Windows `%APPDATA%\.minecraft`, macOS `~/Library/Application Support/minecraft`,
Linux `~/.minecraft`). Launchers with instances (CurseForge, Modrinth App, Prism, MultiMC,
ATLauncher…) give each instance its own; use the launcher's "open folder" option.

## The files

| File | What's in it | Shared by |
|---|---|---|
| `config/chatlink/chatlink.json` | All your [settings](Settings) | every world |
| `config/chatlink/queue.json` | Bits effects waiting to run (the [bits queue](How-ChatLink-Works#what-happens-to-a-bits-command)) | every world |
| `config/chatlink/profile.json` | Every world you've played ("runs") and their latest numbers: the source of the lifetime stats | every world |
| `saves/<world>/chatlink/run.json` | This world's ChatLink numbers: streaks, revives, last death, biomes, chat scoreboard, whether you're waiting for a revive, and a run id | that world |

Minecraft's own statistics (deaths, kills, distances…) are stored by Minecraft in the world as
usual. ChatLink reads them; it doesn't copy them.

## When things are saved

- **Settings:** when you press Done on the settings screen.
- **Queue:** whenever something is added or removed.
- **World data and lifetime stats:** every 10 seconds when something changed, whenever Minecraft
  saves, after a death, and when you leave the world.

All files are written safely (to a temporary file first, then swapped in), so a crash won't leave a
half-written file.

## Common jobs

| I want to… | Do this (game closed) |
|---|---|
| Reset all settings | Delete `chatlink.json` |
| Empty the bits queue | `/chatlink queue clear` in game, or delete `queue.json` |
| Start lifetime stats from zero | Delete `profile.json` |
| Leave a world out of lifetime stats | Survival worlds are left out while **Count non-hardcore worlds** is off. Hardcore worlds always count. To drop a finished world from the totals, delete its entry under `"runs"` in `profile.json` (entries show the world `name`); it comes back if you open that world again. |
| Reset one world's ChatLink numbers | Delete `saves/<world>/chatlink/run.json`. The world gets a new run id and starts a new entry in `profile.json`; delete the old entry there too, or the world counts twice in lifetime stats. |
| Copy my setup to another PC or instance | Copy `config/chatlink/chatlink.json` (and `profile.json` to keep lifetime stats) |
| Move a world | Copy the whole world folder; `chatlink/run.json` goes with it |

## Back-ups

Back up `config/chatlink/profile.json` if your lifetime stats matter to you: it's the only place
they live. World back-ups already include each world's `run.json`.

## Logs

ChatLink writes to the game log (`logs/latest.log`), with lines starting with `ChatLink`: loading,
connecting, losing the connection, effects that failed, and commands it couldn't read.
