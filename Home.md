<p align="center">
  <img src="https://raw.githubusercontent.com/TechDaddyKB/chatlink/main/docs/brand/chatlink-icon-256.png" width="128" alt="ChatLink logo">
</p>

# Welcome to the ChatLink wiki

**ChatLink lets your stream's chat play Minecraft with you.**

Think of ChatLink as a walkie-talkie between your Minecraft game and your stream bot (a program like
[Cuebot](https://techdaddydigital.com/cuebot/) or [Streamer.bot](https://streamer.bot) that watches
your chat). The walkie-talkie carries messages both ways:

- **From the game to the bot:** "I died again", "it's day 42", "I've killed 317 zombies". Your bot
  can put these numbers on screen or answer `!deaths` in chat.
- **From the bot to the game:** "Bob spent channel points: send 2 zombies", "Amy cheered 500 bits:
  drop TNT". ChatLink does it in your game and reports back how it went.

ChatLink is careful while it does this. It waits until you're safe, gives refunds when it can't do
something, and never loses an effect someone paid for with bits.

## Start here

| I want to… | Read |
|---|---|
| Install it and get it talking to my bot | [Getting Started](Getting-Started) |
| Understand how it decides what to do | [How ChatLink Works](How-ChatLink-Works) |
| Hook it up to Cuebot | [Using with Cuebot](Using-with-Cuebot) |
| Hook it up to Streamer.bot | [Using with Streamer.bot](Using-with-Streamer.bot) |
| Use it with something else, or on its own | [Other Bots and Using It on Its Own](Other-Bots-and-Using-It-on-Its-Own) |
| See everything chat can do | [Effects](Effects) |
| Fill in the mob lists | [Mob Lists](Mob-Lists) |
| See every number it sends | [Stats and Events](Stats-and-Events) |
| Change how it behaves | [Settings](Settings) |
| Type commands or press keys in game | [Commands and Keys](Commands-and-Keys) |
| Get ideas for rewards, bits and power-ups | [Redeem Ideas](Redeem-Ideas) |
| Know what's different on my Minecraft version | [Minecraft Versions](Minecraft-Versions) |
| Know what's different on my mod loader | [Mod Loaders](Mod-Loaders) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |

![ChatLink in game: the status line with timers, a toast, colour-coded chat lines and an on-screen title](https://raw.githubusercontent.com/TechDaddyKB/chatlink/main/docs/images/in-game.png)

## The short version

1. Download the right `.jar` for your Minecraft version and mod loader from
   [Releases](https://github.com/TechDaddyKB/chatlink/releases) (the table on
   [Getting Started](Getting-Started#2-pick-the-right-jar) tells you which one).
2. Put it in your game's `mods` folder, next to your other mods.
3. Start a WebSocket server in your bot on `ws://127.0.0.1:9000/` (Cuebot and Streamer.bot both
   can).
4. Open a single-player world. The little status line in the corner turns green: **ChatLink ● live**.

## What works where

ChatLink runs on **every Minecraft release from 1.20 to 26.4**, on **Fabric, Quilt, NeoForge and
Forge** (a few version and loader combinations don't exist; see [Minecraft Versions](Minecraft-Versions)).
Everything on this wiki works the same everywhere unless a page says otherwise. Small differences
are listed on [Minecraft Versions](Minecraft-Versions) and [Mod Loaders](Mod-Loaders).

ChatLink works in **single-player worlds**, new or old, **hardcore or survival**. It does nothing on
multiplayer servers (yet).

## All pages

- **Basics:** [Getting Started](Getting-Started) · [How ChatLink Works](How-ChatLink-Works) ·
  [Settings](Settings) · [Commands and Keys](Commands-and-Keys) · [Hardcore and Revives](Hardcore-and-Revives)
- **What it does:** [Effects](Effects) · [Mob Lists](Mob-Lists) · [Stats and Events](Stats-and-Events)
- **Bots:** [Using with Cuebot](Using-with-Cuebot) · [Using with Streamer.bot](Using-with-Streamer.bot) ·
  [Other Bots and Using It on Its Own](Other-Bots-and-Using-It-on-Its-Own) · [Message Reference](Message-Reference)
- **Ideas:** [Redeem Ideas](Redeem-Ideas)
- **Differences:** [Minecraft Versions](Minecraft-Versions) · [Mod Loaders](Mod-Loaders)
- **Help:** [Troubleshooting and FAQ](Troubleshooting-and-FAQ) · [Files and Data](Files-and-Data) ·
  [Building from Source](Building-from-Source)

*This wiki describes ChatLink 0.3.1 and newer, and was checked against its source code.*
