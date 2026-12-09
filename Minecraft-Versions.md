# Minecraft Versions

**In short:** ChatLink does the same things on every Minecraft version from 1.20 to 26.4. The
differences are small: which mobs and potion effects exist, a couple of travel stats, a second on
the toast, and how chat damage is measured on older Fabric. This page lists every one of them.

---

## The core is the same everywhere

On every supported version and loader you get all 34 [effects](Effects), every
[stat and event](Stats-and-Events), all [settings](Settings), [commands and keys](Commands-and-Keys),
the three [revive modes](Hardcore-and-Revives), the safety rails, refunds and the bits queue. The
messages to and from your bot are identical, so one bot setup works for every version.

Each ChatLink jar was started in a real game of every Minecraft version it covers, with every
loader, and passed the same checks: it loads, applies its game hooks, draws the status line, sends
the join snapshot, runs channel-point and bits effects and mob spawns, answers stat requests, reads
broken JSON, and refuses a switched-off tier.

## Which version needs which Java

You don't install Java for ChatLink: your launcher already runs the right one for your game.

| Minecraft | Java |
|---|---|
| 1.20 – 1.20.4 | 17 or newer |
| 1.20.5 – 1.21.11 | 21 or newer |
| 26.1 – 26.4 | 25 or newer |

## Mobs, potion effects and stats by version

These are differences in **Minecraft** itself that ChatLink follows.

| What | Exists from | What ChatLink does on older versions |
|---|---|---|
| **Breeze** (in the default **high** mob list) | 1.21 (1.20.3–1.20.6 only with the "Update 1.21" experiment on) | Random picks from the high tier skip it. `mob=breeze` gets `unknown_mob` (before 1.20.3) or `spawn_failed` (experiment off). |
| **Bogged** | 1.21 (1.20.5–1.20.6 with the experiment) | Not in the default lists; same rules if you add it. |
| **Armadillo** (in the default **passive** list) | 1.20.5 | Random passive picks skip it; `mob=armadillo` gets `unknown_mob`. |
| **Creaking** | 1.21.4 (1.21.2–1.21.3 with the "Winter Drop" experiment) | Not in the default lists. |
| **Happy ghast** | 1.21.6 | `dist_happy_ghast_m` is always 0 before it. |
| **Copper golem** | 1.21.9 | Not in the default lists. |
| **Nautilus**, zombie nautilus, camel husk, parched | 1.21.11 | `dist_nautilus_m` is always 0 before it. |
| **Sulfur cube** | 26.2 | Not in the default lists. |
| **Frostbite** | 26.4 | Not in the default lists. |
| **Potion effects** `infested`, `oozing`, `weaving`, `wind_charged` (in the bad-potion list) | 1.20.5 | Random `potion` picks skip them; naming one gets `unknown_effect`. |
| **`kills_<mob>` keys** | — | There's one key for every mob that exists **and is switched on in your world**, so newer versions have more keys (`kills_breeze` from 1.21, `kills_creaking` from 1.21.4, `kills_happy_ghast` from 1.21.6…). Make overlays robust to a missing key on older versions. |

Everything else in the default lists (mobs, items, buffs) exists on every version from 1.20.

---

## Version by version

Each section says what **you'll notice**, and what's done differently **under the hood** (no
difference to you or your bot, listed for completeness).

### 1.20 and 1.20.1

You'll notice:
- No breeze, bogged or armadillo; no infested/oozing/weaving/wind_charged effects (see the table).
- The effect **toast** stays up about **5 seconds** (4 on 1.20.3 and newer).
- **Fabric/Quilt:** `chat_damage` counts damage before armour (see
  [Mod Loaders › Fabric on older versions](Mod-Loaders#fabric-on-older-versions)).
- **Forge:** no mixins on these versions; see [Mod Loaders › Forge](Mod-Loaders#forge).
- **NeoForge:** none for 1.20.1 (NeoForge 1.20.1 is a Forge copy; the Forge jar should load there,
  untested).

Under the hood: items are named and given lore with item NBT instead of item components; the game
pause is read from the client; advancements and registries use the older Minecraft names.

### 1.20.2

Same as 1.20.1, except advancements already use the newer internal form. No NeoForge build
(ChatLink's build tool doesn't support NeoForge 1.20.2).

### 1.20.3 and 1.20.4

You'll notice:
- The breeze exists but is behind the "Update 1.21" experiment (see the table).
- The toast is 4 seconds from here on.
- **Fabric/Quilt:** `chat_damage` as on 1.20.1.
- **NeoForge:** 1.20.4 only (1.20.3 only ever had a short-lived beta).

Under the hood: the server's own pause state is used from here on.

### 1.20.5 and 1.20.6

You'll notice:
- Armadillo and the four new potion effects exist.
- **NeoForge:** 1.20.6 only. **Forge:** 1.20.6 only (Forge skipped 1.20.5). From here on Forge
  uses ChatLink's mixins like the other loaders.

Under the hood: item components replace item NBT; Fabric API's save event is used (before, ChatLink
saved on its own timer only; it saves changed data every 10 seconds on every version anyway); Java 21.

### 1.21 and 1.21.1

You'll notice:
- The breeze and bogged are normal mobs.
- **Fabric/Quilt:** `chat_damage` still counts damage before armour (until 1.21.2).
- **Forge 1.21** (beta): the status line is drawn together with the chat overlay
  ([Mod Loaders › Forge](Mod-Loaders#forge)). Forge 1.21.1 draws it normally.

### 1.21.2, 1.21.3 and 1.21.4

You'll notice:
- The creaking (experiment on 1.21.2–1.21.3, normal on 1.21.4).
- **Fabric/Quilt:** `chat_damage` now counts the final damage, after armour, like the other loaders.
- **Forge:** no 1.21.2 build (Forge skipped it).

Under the hood: newer names for spawning, teleporting and world height.

### 1.21.5

Under the hood only: Fabric's newer join event; the hotbar slot is read through newer methods.

### 1.21.6, 1.21.7 and 1.21.8

You'll notice:
- The happy ghast, and `dist_happy_ghast_m` counts.
- **Forge 1.21.6 and 1.21.7** (beta): the status line is drawn with the chat overlay. Forge 1.21.8
  draws it normally.

Under the hood: Fabric's newer HUD element registry; Forge's new event system (EventBus 7) from 1.21.6.

### 1.21.9 and 1.21.10

You'll notice:
- The copper golem.
- ChatLink's keys have their own **ChatLink** category in Controls with Minecraft's new key
  categories. (Before 1.21.9 they're in a "ChatLink" section too; it looks almost the same.)

### 1.21.11

You'll notice:
- The nautilus and friends, and `dist_nautilus_m` counts.

Under the hood: Minecraft renamed its "resource locations" to "identifiers".

### 26.1, 26.1.1 and 26.1.2

Under the hood: Minecraft is no longer obfuscated; the day/night clock and a few other internals
changed names. Java 25.

### 26.2 and 26.3

You'll notice:
- The sulfur cube.

Under the hood: the open screen and toasts moved inside Minecraft. No visible difference.

### 26.4

You'll notice:
- The frostbite.
- **`/chatlink test` has no tab completion** for effect names. Minecraft 26.4 only allows its own
  kinds of suggestions. The command itself works; type the effect name in full.
- **Quilt** doesn't support 26.4 yet, and **Forge** has no 26.4 build.

---

## Things that are the same, even if you'd expect them not to be

- **Item names and lore** look identical on every version, although they're stored differently
  before 1.20.5.
- **The `time` effect** moves the clock forward the same way everywhere, although 26.1 replaced
  Minecraft's clock.
- **Advancement kinds** (`task`, `goal`, `challenge`) are the same words on every version.
- **Your old worlds:** ChatLink's world data (`<world>/chatlink/run.json`) and settings keep working
  when you update Minecraft or ChatLink. When Minecraft upgrades a world, ChatLink's data comes
  along.
