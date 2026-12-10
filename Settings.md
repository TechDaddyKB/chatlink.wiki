# Settings

**In short:** every setting is on ChatLink's own settings screen. Open it from your loader's mod
list or with `/chatlink config`. Changes apply as you make them; **Done** saves them.

---

## Opening the settings

| Where you play | How to open it |
|---|---|
| Fabric or Quilt with **Mod Menu** | **Mods** button → ChatLink → the settings (gear) button |
| NeoForge or Forge | **Mods** button on the title screen or pause menu → ChatLink → **Config** |
| Anywhere, any loader | type `/chatlink config` in chat (in a world) |

The screen has **8 pages**: a menu page lists them, and each page has a **Back** button (plus
**< Prev** / **Next >** when a page has more settings than fit on your screen). Hover over a setting
to see a short explanation.

Every change applies **straight away**, while the screen is open; there's no cancel button. Pressing
**Done** (or Esc) saves to `config/chatlink/chatlink.json` in your game folder
([Files and Data](Files-and-Data)), tells your bot the new `capabilities`, and reconnects if you
changed the connection settings.

**Lists** (mobs, gift items) are edited as text, separated by commas:
`zombie, skeleton, spider` or `bread 8, torch 16`.

Every setting below shows its **name on the screen**, its **key** in `chatlink.json`, its
**default**, and the range the screen allows.

---

## Connection

| Setting | Key | Default | Range | What it does |
|---|---|---|---|---|
| **Connect to the bot** | `connectionEnabled` | on | on/off | Off means ChatLink never connects. Everything else in the game still works (`/chatlink test`, stats tracking). |
| **Bot address** | `serverUrl` | `ws://127.0.0.1:9000/` | text | Where your bot's WebSocket server is. `127.0.0.1` means "this computer". If your bot runs on another PC, use that PC's address, like `ws://192.168.1.20:9000/`. Changing it reconnects straight away. |
| **Retry every (s)** | `reconnectSeconds` | 30 | 5–600 | How long to wait before calling again after the bot didn't answer or the line dropped. |
| **Send changed stats every (s)** | `statBatchSeconds` | 5 | 1–120 | How often changed stats are sent. Big moments (deaths, events) never wait for this. |
| **Send coordinates** | `sendPosition` | on | on/off | Puts your `x`, `y`, `z` in the stats. Turn it off to keep your base's location off stream; the keys are then sent empty. Death coordinates (`last_death_x`…) are always sent. |
| **Count non-hardcore worlds** | `countNonHardcoreWorlds` | off | on/off | Whether survival (non-hardcore) worlds count toward your **lifetime** stats and best streak. Off keeps test worlds out. The current world's own stats are always sent either way. A world's counted/not-counted state is updated when you open it, so changing this affects other survival worlds the next time each is opened. |

## Danger tiers

Which kinds of effect chat may use. See [How ChatLink Works › Danger tiers](How-ChatLink-Works#danger-tiers).
Mob spawns ignore these switches; they have their own on the **Mobs** page.

| Setting | Key | Default | What it allows |
|---|---|---|---|
| **Helpful** | `allowHelpful` | on | Gifts, healing, buffs, pets, golems, repairs |
| **Harmless** | `allowHarmless` | on | Weather (not thunder), daytime skips, swap hands, rename, fake creeper hiss, title, junk gifts |
| **Annoying** | `allowAnnoying` | on | Shuffles, junk fill, drop held item, wear down tool, hotbar lock, bad potions, mouse tricks, spin, freeze, hunger drain, thunder, skipping to night |
| **Dangerous** | `allowDangerous` | on | Lightning next to you, launch, random teleport, fire, stealing an item, levitation and poison |
| **Lethal** | `allowLethal` | **off** | TNT at your feet, lightning that hits you |

The same page has two time limits:

| Setting | Key | Default | Range | What it does |
|---|---|---|---|---|
| **Default effect length (s)** | `defaultEffectSeconds` | 30 | 1–3600 | Used by a timed effect that has no default of its own. Every timed effect has its own default today (see [Effects](Effects)), so this is a fallback. |
| **Longest effect (s)** | `maxEffectSeconds` | 300 | 1–3600 | The most any timed effect may last, whatever chat asks for (fire has its own 8-second limit). |

## Effects (34)

One switch per effect, named by its id (like `tnt` or `random_tp`), with its description and tier
when you hover over it. All are on by default. These are stored in `effectEnabled` in
`chatlink.json` as `"tnt": false` and so on; an effect that isn't listed there is on.

An effect that is switched off is refused for channel points (reason `disabled`) and held in the
queue for bits until you switch it back on. [Effects](Effects) describes all 34.

## Mobs

| Setting | Key | Default | Range | What it does |
|---|---|---|---|---|
| **Low tier** | `mobLowEnabled` | on | on/off | Allows the low-tier list |
| **Medium tier** | `mobMediumEnabled` | on | on/off | Allows the medium-tier list |
| **High tier** | `mobHighEnabled` | on | on/off | Allows the high-tier list |
| **Boss tier** | `mobBossEnabled` | **off** | on/off | Allows the boss list |
| **Passive mobs** | `passiveMobsEnabled` | on | on/off | Allows `spawn_passive` |
| **Low tier mobs** | `mobsLow` | zombie, skeleton, spider, slime, silverfish | list | |
| **Medium tier mobs** | `mobsMedium` | creeper, witch, enderman, drowned, husk, stray, pillager, phantom | list | |
| **High tier mobs** | `mobsHigh` | blaze, wither_skeleton, vindicator, evoker, ravager, piglin_brute, breeze, ghast | list | |
| **Boss tier mobs** | `mobsBoss` | warden, wither, elder_guardian | list | |
| **Passive mobs** (list) | `mobsPassive` | chicken, cow, pig, sheep, rabbit, fox, frog, goat, llama, armadillo, turtle, mooshroom | list | |
| **Most mobs per redeem** | `maxMobsPerRedeem` | 5 | 1–50 | The most `count=` can ask for. Bosses are always 1. |
| **Spawn distance min** | `spawnMinDistance` | 4 | 1–64 | Mobs appear at least this many blocks away… |
| **Spawn distance max** | `spawnMaxDistance` | 10 | 1–64 | …and at most this many. If you set max below min, mobs spawn at exactly the min distance (and max is raised to min the next time the game starts). |
| **Hostile mobs target you** | `chatMobsTargetPlayer` | on | on/off | Hostile chat mobs come straight for you instead of wandering. |

**About the mob lists:**

- **Ready-made lists for every mob, sorted by damage:** [Mob Lists](Mob-Lists).
- Use Minecraft's mob ids: `zombie`, `wither_skeleton`, `iron_golem`. You can write
  `minecraft:zombie` too. Mobs from other mods work with their full id, like `othermod:dragon`.
- A mob may sit in one list only. If you put it in two, the first tier (low → medium → high →
  boss) wins.
- A viewer can name a specific mob (`mob=creeper`) only if it's on one of the lists and that list's
  tier is on.
- If a list has a mob your Minecraft version doesn't have (the **breeze** before 1.21, the
  **armadillo** before 1.20.5), random picks simply skip it. See [Minecraft Versions](Minecraft-Versions).

## Gifts

| Setting | Key | Default | Range |
|---|---|---|---|
| **Junk items** | `giftJunk` | dirt 16, rotten_flesh 8, poisonous_potato 4, dead_bush 4, wheat_seeds 16, gravel 16, kelp 8, string 4, bone 4, stick 16 | list |
| **Useful items** | `giftUseful` | bread 8, torch 16, cooked_beef 8, oak_log 16, iron_ingot 4, arrow 16, coal 8, golden_carrot 4, shield 1, water_bucket 1 | list |
| **Rare items** | `giftRare` | diamond 2, golden_apple 1, ender_pearl 4, totem_of_undying 1, netherite_scrap 1, diamond_pickaxe 1, experience_bottle 16, name_tag 1 | list |
| **Most items per redeem** | `maxItemsPerRedeem` | 64 | 1–2304 |

Each entry is an item id and how many: `bread 8`. Leave the number out for one. A list entry may
hold at most 4 stacks of its item (`bread 500` gives 256 bread, `shield 9` gives 4 shields). A
viewer asking for a specific item (`item=shield count=10`) gets the count they ask for, up to
**Most items per redeem**. Items from other mods work with their full id (`othermod:ruby 3`).

Junk gifts count as **Harmless**, useful and rare gifts as **Helpful**. A viewer can ask for a
specific item (`item=diamond`) only if it's on one of the three lists. **Junk fill** uses the junk
list too.

## Safety rails

These only apply to **channel-point** effects; bits effects always skip them.
[How ChatLink Works › The safety rails](How-ChatLink-Works#the-safety-rails) explains each one.

| Setting | Key | Default | Range | Holds |
|---|---|---|---|---|
| **Safety rails on** | `railsEnabled` | on | on/off | Off switches every rail below off at once |
| **Grace after joining (s)** | `graceJoinSeconds` | 30 | 0–600 | Annoying and worse, after loading a world |
| **Grace after revive/respawn (s)** | `graceReviveSeconds` | 30 | 0–600 | Annoying and worse, after any revive or normal respawn |
| **Grace after dimension change (s)** | `graceDimensionSeconds` | 10 | 0–600 | Annoying and worse, after a portal |
| **Grace after sleeping (s)** | `graceSleepSeconds` | 5 | 0–600 | Annoying and worse, after you wake up |
| **Low health (half-hearts)** | `lowHealthThreshold` | 8 | 0–40 | Dangerous and Lethal (and high/boss mobs) while your health is below this. 8 half-hearts = 4 hearts. |
| **Gap between harmful effects (s)** | `harmfulGapSeconds` | 10 | 0–600 | Annoying and worse, until this long after the last harmful effect |
| **Most live chat mobs** | `maxLiveChatMobs` | 30 | 1–500 | Mob spawns, while this many chat mobs are alive (in all dimensions). Chat mobs you've tamed don't count. |

Setting a grace to 0 turns that grace off. There's no setting for the **falling** rail: dangerous
effects always wait while you're falling more than 3 blocks (only when the rails are on).

## Queue and revive

| Setting | Key | Default | Range | What it does |
|---|---|---|---|---|
| **Points: wait up to (s)** | `refundWaitSeconds` | 60 | 0–600 | How long a blocked channel-point effect waits before it's refused (and refunded). 0 refuses it on the next game tick. |
| **Wait while a menu is open** | `waitWhileInMenus` | on | on/off | Treat an open inventory, chest or other screen like a pause: effects wait until you close it. Applies to bits too. |
| **Bits: seconds between effects** | `paidSpacingSeconds` | 5 | 0–600 | The gap between two queued bits effects. |
| **Bits chaos mode** | `paidChaosMode` | off | on/off | Fire every queued bits effect at once, no gap. |
| **Hardcore revive mode** | `reviveMode` | `CHAT` | AUTO / CHAT / IN_PLACE | What happens when you die in hardcore. See [Hardcore and Revives](Hardcore-and-Revives). |
| **Health after revive (half-hearts)** | `reviveHealth` | 10 | 1–40 | Your health after a chat or in-place revive (10 = 5 hearts). |
| **Invulnerable after revive (s)** | `reviveInvulnerableSeconds` | 5 | 0–60 | No damage at all for this long after a revive. |

## Feedback and HUD

| Setting | Key | Default | Range | What it does |
|---|---|---|---|---|
| **Chat line** | `feedbackChatLine` | on | on/off | A line in game chat for each effect, and ChatLink's own messages ("Revived!") |
| **Toast** | `feedbackToast` | on | on/off | A small pop-up in the corner for each effect |
| **Sound** | `feedbackSound` | on | on/off | A note for each effect: high for friendly, low for harmful |
| **Name tags on chat mobs** | `feedbackNameTags` | on | on/off | Spawned mobs show the viewer's name above their head |
| **"Gift from" on items** | `feedbackGiftLore` | on | on/off | Gifted items get a "Gift from bob" line |
| **Status line** | `hudEnabled` | on | on/off | The small line with connection, pause, queue and timers |
| **Status line corner** | `hudCorner` | `TOP_LEFT` | TOP_LEFT / TOP_RIGHT / BOTTOM_LEFT / BOTTOM_RIGHT | Which corner |
| **Offset X** | `hudOffsetX` | 4 | 0–1000 | Distance from the side of the screen, in GUI pixels |
| **Offset Y** | `hudOffsetY` | 4 | 0–1000 | Distance from the top or bottom |

Pets and golems are always named after the viewer, even with name tags off.

---

## Editing `chatlink.json` by hand

You can edit `config/chatlink/chatlink.json` with any text editor **while the game is closed** (the
game rewrites the file when you save in the settings screen). Some values are corrected when it
loads: **Retry every** is at least 5, **Send changed stats every** is at least 1, spawn distance min
is at least 1 and max at least min, and empty list entries are dropped. Settings added by newer
versions of ChatLink are written into the file with their defaults the next time you start the game.

To go back to all the defaults, close the game and delete `chatlink.json`.
