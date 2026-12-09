# Getting Started

**In short:** pick the jar that matches your Minecraft version and mod loader, drop it in your
`mods` folder, start a WebSocket server in your bot, open a single-player world.

---

## 1. What you need

- **Minecraft Java Edition**, any release from **1.20 to 26.4**.
- A **mod loader**: Fabric, Quilt, NeoForge or Forge. If you already play with mods, you have one.
  Not sure which? Look at your launcher's profile or instance; it says "Fabric", "Forge" and so on.
- **Fabric API** if you use **Fabric or Quilt**. It's a separate mod almost every Fabric mod needs.
  Get the one for your Minecraft version from [Modrinth](https://modrinth.com/mod/fabric-api) or
  [CurseForge](https://www.curseforge.com/minecraft/mc-mods/fabric-api).
- **A stream bot with a WebSocket server**, such as [Cuebot](Using-with-Cuebot) or
  [Streamer.bot](Using-with-Streamer.bot). You can also [use something else, or no bot at all](Other-Bots-and-Using-It-on-Its-Own).
- *Optional:* **Mod Menu** (Fabric/Quilt) adds a settings button to the mod list. NeoForge and
  Forge already have one. Without it, type `/chatlink config` in game.

You don't need to install Java yourself. ChatLink uses whatever Java your game already runs on.

## 2. Pick the right jar

Go to [Releases](https://github.com/TechDaddyKB/chatlink/releases) and open the newest one. Every
jar is named like this:

```
chatlink-<loader>-<Minecraft versions>-<ChatLink version>.jar
chatlink-fabric-1.21.2-1.21.4-0.3.1.jar   ← Fabric, works on 1.21.2, 1.21.3 and 1.21.4
```

One jar often covers a few Minecraft versions. Find your version in the table and download the jar
for your loader. **Quilt uses the Fabric jar.**

| Your Minecraft | Fabric or Quilt | NeoForge | Forge |
|---|---|---|---|
| 1.20, 1.20.1 | `fabric-1.20-1.20.1` | use the Forge jar¹ | `forge-1.20-1.20.1` (beta) |
| 1.20.2 | `fabric-1.20.2` | not available | `forge-1.20.2` |
| 1.20.3 | `fabric-1.20.3-1.20.4` | not available | `forge-1.20.3-1.20.4` (beta) |
| 1.20.4 | `fabric-1.20.3-1.20.4` | `neoforge-1.20.4` | `forge-1.20.3-1.20.4` (beta) |
| 1.20.5 | `fabric-1.20.5-1.20.6` | not available | not available |
| 1.20.6 | `fabric-1.20.5-1.20.6` | `neoforge-1.20.6` | `forge-1.20.6` |
| 1.21 | `fabric-1.21-1.21.1` | `neoforge-1.21-1.21.1` | `forge-1.21` (beta) |
| 1.21.1 | `fabric-1.21-1.21.1` | `neoforge-1.21-1.21.1` | `forge-1.21.1` |
| 1.21.2 | `fabric-1.21.2-1.21.4` | `neoforge-1.21.2-1.21.4` (beta) | not available |
| 1.21.3, 1.21.4 | `fabric-1.21.2-1.21.4` | `neoforge-1.21.2-1.21.4` (beta) | `forge-1.21.3-1.21.4` |
| 1.21.5 | `fabric-1.21.5` | `neoforge-1.21.5` | `forge-1.21.5` |
| 1.21.6, 1.21.7 | `fabric-1.21.6-1.21.8` | `neoforge-1.21.6-1.21.8` (beta) | `forge-1.21.6-1.21.7` (beta) |
| 1.21.8 | `fabric-1.21.6-1.21.8` | `neoforge-1.21.6-1.21.8` (beta) | `forge-1.21.8` |
| 1.21.9, 1.21.10 | `fabric-1.21.9-1.21.10` | `neoforge-1.21.9-1.21.10` (beta) | `forge-1.21.9-1.21.10` (beta) |
| 1.21.11 | `fabric-1.21.11` | `neoforge-1.21.11` | `forge-1.21.11` |
| 26.1, 26.1.1 | `fabric-26.1-26.1.2` | `neoforge-26.1-26.1.1` (beta) | `forge-26.1-26.1.2` (beta) |
| 26.1.2 | `fabric-26.1-26.1.2` | `neoforge-26.1.2` | `forge-26.1-26.1.2` (beta) |
| 26.2 | `fabric-26.2` | `neoforge-26.2` | `forge-26.2` |
| 26.3 | `fabric-26.3` | `neoforge-26.3` | `forge-26.3` |
| 26.4 | `fabric-26.4` (Quilt: no loader yet) | `neoforge-26.4` (beta) | not available |

¹ NeoForge for 1.20.1 is a copy of Forge and loads Forge mods, so the Forge jar should work there.
This combination hasn't been tested.

**What "beta" means:** the jar was built against a beta (test) version of that loader, because that's
all the loader offered for that Minecraft version. The jar name ends in `-beta`. It was still tested
in a real game on every Minecraft version it covers. "Not available" means the loader has no build
for that Minecraft version, or one ChatLink can't be built for. [Mod Loaders](Mod-Loaders) explains
each gap.

## 3. Put it in your mods folder

Every launcher keeps a `mods` folder for each profile or instance. Drop the jar in there, next to
your other mods. Don't unzip it.

- **Launchers with a mod manager** (CurseForge app, Modrinth App, Prism Launcher, MultiMC,
  ATLauncher, GDLauncher and others): open your profile or instance and look for the option that
  opens its folder (often called *Open Folder*). The `mods` folder is inside. Most also let you
  drag the jar onto the instance's mod list.
- **The official Minecraft Launcher** (with Fabric, Quilt, NeoForge or Forge installed through
  its installer): the mods folder is inside your `.minecraft` folder:
  - Windows: `%APPDATA%\.minecraft\mods` (paste this into the File Explorer address bar)
  - macOS: `~/Library/Application Support/minecraft/mods`
  - Linux: `~/.minecraft/mods`

  If the `mods` folder isn't there, create it.

Only keep **one** ChatLink jar in the folder. To update, delete the old jar and put the new one in.

## 4. Start your bot's WebSocket server

ChatLink is the one that *calls*; your bot *answers*. So your bot needs a WebSocket server, and
ChatLink connects to it. Out of the box ChatLink calls **`ws://127.0.0.1:9000/`**: port 9000 on
this computer.

- **Cuebot:** follow [Using with Cuebot](Using-with-Cuebot) (about 5 minutes, includes a ready-made
  import).
- **Streamer.bot:** follow [Using with Streamer.bot](Using-with-Streamer.bot).
- **Anything else:** see [Other Bots and Using It on Its Own](Other-Bots-and-Using-It-on-Its-Own).

If your bot's server uses a different port or address, change **Bot address** in the
[settings](Settings#connection).

## 5. Start the game and check the status line

Start Minecraft and open a single-player world. In the top-left corner you'll see the status line:

| It says | Meaning |
|---|---|
| `ChatLink ● live` (green) | Connected. You're ready. |
| `ChatLink ◌ connecting…` (yellow) | Trying right now. |
| `ChatLink ○ offline, retry 23s` (red) | Your bot isn't answering. ChatLink tries again by itself every 30 seconds. |
| `ChatLink ○ off` (grey) | **Connect to the bot** is switched off in the settings. |

ChatLink connects as soon as the game starts, even on the title screen, so your bot already gets
your lifetime stats there. When you open a world, it sends everything about that world.

You can also type `/chatlink` in chat to see the connection, the queue and more.
[Commands and Keys](Commands-and-Keys) lists every command.

## 6. Try it out

- In game: `/chatlink test heal`, or `/chatlink test spawn tier=low count=2`. Test effects skip
  every safety check, so they run straight away.
- From your bot: send `{"cmd":"heal","viewer":"me"}`. Cuebot users can run the ready-made
  **ChatLink Test** actions.

Then read [How ChatLink Works](How-ChatLink-Works) (5 minutes), set up rewards with
[Redeem Ideas](Redeem-Ideas), and change what you like in [Settings](Settings).

## Before your first stream: a checklist

- [ ] The status line says **live**.
- [ ] You chose a [revive mode](Hardcore-and-Revives) (if you play hardcore).
- [ ] You checked which [danger tiers](Settings#danger-tiers) chat may use. **Lethal** (TNT, direct
      lightning) is **off** by default, and the **Boss** mob tier is off too.
- [ ] You know the **panic key**, **F8**: it pauses every chat effect at once. Press it again to
      resume.
- [ ] You know **F9** removes every mob chat spawned.
- [ ] **Send coordinates** is off if you don't want your base's location shown on stream (it's on
      by default).
