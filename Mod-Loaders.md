# Mod Loaders

**In short:** ChatLink behaves the same on Fabric, Quilt, NeoForge and Forge. What differs is where
you open the settings, what else you need installed, which Minecraft versions each loader has, and
a handful of tiny details on some versions, all listed below.

---

## At a glance

| | Fabric | Quilt | NeoForge | Forge |
|---|---|---|---|---|
| Jar to use | `chatlink-fabric-…` | the **Fabric** jar | `chatlink-neoforge-…` | `chatlink-forge-…` |
| Also needs | Fabric API | Fabric API | nothing | nothing |
| Settings button | with Mod Menu: Mods › ChatLink | with Mod Menu: Mods › ChatLink | Mods › ChatLink › Config | Mods › ChatLink › Config |
| `/chatlink config` | yes | yes | yes | yes |
| Minecraft versions | 1.20 – 26.4 | 1.20 – 26.3 | 1.20.4, 1.20.6 – 26.4 | 1.20 – 1.20.4, 1.20.6 – 1.21.1, 1.21.3 – 26.3 |
| Settings file | `config/chatlink/chatlink.json` | same | same | same |

Everything else (effects, stats, events, commands, keys, revives, bot messages) is the same on all
four. The [Getting Started](Getting-Started#2-pick-the-right-jar) table names the exact jar for
each version.

---

## Fabric

- **Needs:** [Fabric API](https://modrinth.com/mod/fabric-api) for your Minecraft version. ChatLink
  itself asks for Fabric Loader 0.14.21 or newer; in practice, use the loader your Fabric API asks
  for.
- **Optional:** [Mod Menu](https://modrinth.com/mod/modmenu) adds ChatLink's settings button to the
  mod list.
- **Versions:** every Minecraft release from 1.20 to 26.4. One jar often covers several versions
  (like `fabric-1.21.2-1.21.4`).

### Fabric on older versions

Fabric API offers fewer events on older Minecraft, so ChatLink does a few things its own way there.
You won't notice any of them, except the first:

| Minecraft | What's different | Effect on you |
|---|---|---|
| 1.20 – 1.21.1 | Damage is seen as it's dealt, before armour reduces it | `chat_damage` (hearts chat's mobs and TNT did to you) can read a bit higher than on newer versions or other loaders. Everything else, including `closest_call`, is unaffected. |
| 1.20 – 1.21.4 | The "player joined" moment comes from Fabric's connection event, a moment earlier, so ChatLink waits for the end of that game tick | None |
| 1.20 – 1.20.4 | Fabric API has no "world saving" event | None: ChatLink also saves its data every 10 seconds when something changed, on every version |
| 1.20 – 1.21.5 | The status line is drawn with Fabric's older HUD callback | None |

## Quilt

- Quilt runs **Fabric mods**, so use the **Fabric jar**, with **Fabric API**.
- Tested with Quilt Loader 0.30.2 on every Minecraft version from 1.20 to 26.3. Quilt has no
  loader for 26.4 yet.
- Everything on this wiki about Fabric applies to Quilt too.
- If you use Quilted Fabric API (QFAPI) instead of Fabric API, it should work, but only Fabric API
  was tested.

## NeoForge

- **Needs:** nothing besides NeoForge.
- **Settings:** **Mods** (title screen or pause menu) › ChatLink › **Config**.
- **Versions:** 1.20.4, and every release from 1.20.6 to 26.4.
  - **1.20.1:** NeoForge for 1.20.1 is a copy of Forge and loads Forge mods. Use the Forge
    `1.20-1.20.1` jar. Not tested.
  - **1.20.2:** ChatLink's build tool (ModDevGradle) doesn't support NeoForge 1.20.2.
  - **1.20.3, 1.20.5:** NeoForge only had short-lived betas for these; there's no ChatLink build.
- **Beta builds:** for 1.21.2–1.21.4, 1.21.6–1.21.8, 1.21.9–1.21.10, 26.1–26.1.1 and 26.4 the jar
  was built against a NeoForge beta (the name ends in `-beta`). They were tested on each version
  they cover, with that version's NeoForge.

Small differences, none visible:

| Minecraft | What's different |
|---|---|
| 1.20.4 | NeoForge reads the older `mods.toml` metadata and has no separate client entry point; the status line uses NeoForge's older overlay system. |
| 1.20.6 – 1.21.5 | The status line is a vanilla HUD layer registered through NeoForge. |
| 1.20.4 | Ticks use NeoForge's older tick event. |
| 1.20.4 – 1.20.6 | Damage uses NeoForge's older damage events. |

## Forge

- **Needs:** nothing besides Forge.
- **Settings:** **Mods** › ChatLink › **Config**.
- **Versions:** 1.20 – 1.20.4, 1.20.6 – 1.21.1, 1.21.3 – 26.3. Forge has no build for 1.20.5,
  1.21.2 or 26.4.
- **Beta builds:** 1.20–1.20.1, 1.20.3–1.20.4, 1.21, 1.21.6–1.21.7, 1.21.9–1.21.10 and 26.1–26.1.2
  were built against Forge betas.

### Forge 1.20 to 1.20.4

These versions still use Minecraft's old "SRG" internal names, so ChatLink ships **without mixins**
(small patches to Minecraft's code) there and uses Forge's own events instead:

- **Advancements** come from Forge's "advancement earned" event. Same result.
- **AUTO revive mode** in hardcore: ChatLink can't stop the switch to spectator, so it switches you
  back to survival one game tick (1/20 of a second) later. You'll hardly notice.

### Forge 1.21, 1.21.6 and 1.21.7

These Forge versions have no event for adding something to the HUD, so ChatLink draws the status
line together with the **chat overlay**, which Minecraft draws every frame. It looks the same; it
may sit above or below other HUD elements differently.

### Forge 1.20.6 and newer

Normal: mixins, HUD layer, everything as on the other loaders. (Forge 1.20.6–1.21.x ships an older
Mixin library, so ChatLink's mixin settings target Java 17 there, which changes nothing you can
see.)

## Running two loaders' jars at once?

Don't. Keep exactly one ChatLink jar in your `mods` folder: the one for your loader and version.
