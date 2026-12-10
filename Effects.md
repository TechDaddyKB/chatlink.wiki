# Effects

**In short:** 34 things chat can do, in four groups: gifts, mobs, inventory and chaos. Each has
an id (like `spawn`), a danger tier, and options (like `count=3`).

---

## How to read this page

Every effect has:

- an **id**: the name your bot sends as `cmd` (`{"cmd":"heal"}`). Some have extra names
  (**aliases**) that work too.
- a **tier** (see [How ChatLink Works](How-ChatLink-Works#danger-tiers)). Some change tier
  depending on their options.
- **options**: extra details. In JSON: `{"cmd":"spawn","tier":"low","count":2}`. As a line:
  `spawn tier=low count=2`. Numbers outside the allowed range are clamped to the nearest limit, so
  `count=999` becomes the maximum (the one exception, `junk_fill`'s `count`, is noted there).
- a **"timed"** mark if it lasts a while: those show a countdown on the status line.

Every command can also carry `viewer` (who's responsible; shown in game), plus the ids your bot
needs for refunds. [Message Reference](Message-Reference) has the full command format.

When an effect is refused, the reason tells you why. The reasons each effect can give are listed
with it; the general ones (`disabled`, `paused`, `tier_disabled`, the safety rails…) are on
[Message Reference › Reasons](Message-Reference#every-reason).

## All effects at a glance

| Id | Group | Tier | Does |
|---|---|---|---|
| [`give`](#give) | Gift | Helpful (junk: Harmless) | Gives an item |
| [`heal`](#heal) | Gift | Helpful | Heals you |
| [`feed`](#feed) | Gift | Helpful | Fills your hunger |
| [`xp`](#xp) | Gift | Helpful | Gives XP levels |
| [`buff`](#buff) | Gift | Helpful | A good potion effect (timed) |
| [`pet`](#pet) | Gift | Helpful | A tamed wolf, cat or parrot named after the viewer |
| [`golem`](#golem) | Gift | Helpful | An iron golem bodyguard |
| [`repair_tool`](#repair_tool) | Gift | Helpful | Repairs your tool |
| [`spawn`](#spawn) | Mob | by mob tier | Hostile mobs |
| [`spawn_passive`](#spawn_passive) | Mob | Harmless | Passive animals |
| [`shuffle_hotbar`](#shuffle_hotbar) | Inventory | Annoying | Shuffles your hotbar |
| [`shuffle_inventory`](#shuffle_inventory) | Inventory | Annoying | Shuffles your whole inventory |
| [`drop_held`](#drop_held) | Inventory | Annoying | Throws the item in your hand |
| [`swap_hands`](#swap_hands) | Inventory | Harmless | Swaps main hand and off-hand |
| [`junk_fill`](#junk_fill) | Inventory | Annoying | Fills empty slots with junk |
| [`rename_item`](#rename_item) | Inventory | Harmless | Renames the item in your hand |
| [`damage_tool`](#damage_tool) | Inventory | Annoying | Wears down your tool |
| [`steal_item`](#steal_item) | Inventory | Dangerous | Takes away a random stack |
| [`hotbar_lock`](#hotbar_lock) | Inventory | Annoying | Locks your selected hotbar slot (timed) |
| [`weather`](#weather) | Chaos | Harmless (thunder: Annoying) | Clear, rain or thunder |
| [`time`](#time) | Chaos | Harmless (night: Annoying) | Skips to day, noon, night or midnight |
| [`lightning`](#lightning) | Chaos | Dangerous (direct: Lethal) | Lightning next to you, or on you |
| [`potion`](#potion) | Chaos | Annoying (some: Dangerous) | A bad potion effect (timed) |
| [`launch`](#launch) | Chaos | Dangerous | Launches you into the air |
| [`random_tp`](#random_tp) | Chaos | Dangerous | Teleports you to a random safe spot |
| [`tnt`](#tnt) | Chaos | Lethal | Lit TNT at your feet |
| [`creeper_hiss`](#creeper_hiss) | Chaos | Harmless | A (fake) creeper hiss behind you |
| [`hunger_drain`](#hunger_drain) | Chaos | Annoying | Drains your hunger |
| [`fire`](#fire) | Chaos | Dangerous | Sets you on fire |
| [`freeze`](#freeze) | Chaos | Annoying | Nearly freezes you in place (timed) |
| [`invert_mouse`](#invert_mouse) | Chaos | Annoying | Turns your mouse upside down (timed) |
| [`spin`](#spin) | Chaos | Annoying | Spins your view around (timed) |
| [`slow_mouse`](#slow_mouse) | Chaos | Annoying | Makes your mouse very slow (timed) |
| [`title`](#title) | Chaos | Harmless | Shows the viewer's message big on screen |

**Aliases:** `give_item` and `gift` → `give`; `mob`, `spawn_mob` and `spawn_hostile` → `spawn`;
`passive` → `spawn_passive`; `effect` → `potion`; `teleport` → `random_tp`; `hiss` → `creeper_hiss`.
Ids and aliases don't care about capital letters.

---

## Gifts

### give

Gives an item. Either a random item from one of your [gift lists](Settings#gifts), or one the
viewer names.

| Option | Values | Default |
|---|---|---|
| `tier` | `junk` (also `trash`, `low`), `useful`, `rare` (also `high`, `epic`); anything else counts as `useful` | `useful` |
| `item` | an item id from any of your three lists, like `diamond`; may include a count, `"diamond 3"` | (random from `tier`) |
| `count` (or `amount`) | 1 – **Most items per redeem** (64); only used with `item` | 1 |

- With `tier`, the item and how many come from the list entry (`bread 8` gives 8 bread); `count` is ignored.
- With `item`, the item must be on one of the lists (otherwise `item_not_allowed`).
- Junk counts as **Harmless**; useful and rare count as **Helpful**.
- Items go into your inventory; whatever doesn't fit drops at your feet. With **"Gift from" on
  items** on, they get a "Gift from bob" line.

```json
{"cmd":"give","tier":"rare","viewer":"bob"}
{"cmd":"give","item":"golden_apple","count":2,"viewer":"bob"}
```
```
give tier=junk viewer=bob
```
Can refuse with: `unknown_item`, `item_not_allowed`, `gift_list_empty`.

### heal

Heals you. Without options, fully.

| Option | Values | Default |
|---|---|---|
| `amount` (or `hearts`) | hearts to heal | full health |

```json
{"cmd":"heal","viewer":"bob"}
{"cmd":"heal","hearts":3,"viewer":"bob"}
```

### feed

Fills your hunger bar (20) and sets saturation to 10, half its maximum. No options.

### xp

Gives XP levels.

| Option | Values | Default |
|---|---|---|
| `levels` (or `amount`) | 1–30 | 5 |

### buff

A good potion effect. **Timed.**

| Option | Values | Default |
|---|---|---|
| `effect` (or `buff`) | `speed`, `haste`, `strength`, `regeneration`, `resistance`, `fire_resistance`, `water_breathing`, `night_vision`, `jump_boost`, `absorption`, `health_boost`, `saturation`, `luck`, `slow_falling`, `dolphins_grace`, `conduit_power`, `hero_of_the_village` | a random one of these |
| `seconds` (or `duration`) | 1 – **Longest effect** (300) | 30 |
| `level` | 1–3 | 1 |

```json
{"cmd":"buff","effect":"night_vision","seconds":120,"viewer":"bob"}
```
Can refuse with: `effect_not_allowed` (not on the list above), `unknown_effect`.

### pet

A tamed pet that follows you, named after the viewer.

| Option | Values | Default |
|---|---|---|
| `mob` | `wolf` (or `dog`), `cat`, `parrot` | `wolf` |

Pets are never removed by **Remove chat mobs**. Can refuse with: `unknown_pet`, `spawn_failed`.

### golem

An iron golem bodyguard, named after the viewer. It's "player-made", so it won't attack you.
No options. Never removed by **Remove chat mobs**.

### repair_tool

Fully repairs the item in your hand. If that isn't damaged, it repairs the most damaged item in
your inventory. No options. Can refuse with: `nothing_to_repair`.

---

## Mobs

Mobs appear between **Spawn distance min** and **max** blocks from you (4–10 by default), on solid
ground, out of water, where they fit. If no spot is found after 24 tries, they appear where you
stand. Hostile chat mobs go straight for you (unless you turn **Hostile mobs target you** off), never
despawn on their own, and carry the viewer's name (unless **Name tags on chat mobs** is off).

### spawn

Hostile mobs, from a tier (random mob from that tier's list) or a named mob.
Every mob's id and a suggested tier: [Mob Lists](Mob-Lists).

| Option | Values | Default |
|---|---|---|
| `tier` | `low` (`l`, `1`, `easy`), `medium` (`med`, `m`, `2`, `normal`), `high` (`h`, `3`, `hard`), `boss` (`b`, `4`) | `low` |
| `mob` | a mob id on one of your four lists, like `creeper` | (random from `tier`) |
| `count` (or `amount`) | 1 – **Most mobs per redeem** (5); bosses always 1 | 1 |

- The tier **switch** must be on (otherwise `tier_disabled`). The danger tier switches don't apply
  to mobs.
- For the safety rails: low and medium count as Annoying, high as Dangerous, boss as Lethal.
- A named mob must be on a list (otherwise `mob_not_allowed`); its tier is the list it's on.
- Random picks skip mobs that don't exist in your Minecraft version or world.
- If this spawn would take the live chat mobs past **Most live chat mobs**, a channel-point spawn
  waits (`mob_cap`) for the whole request; it doesn't spawn fewer. Bits spawns skip the cap.

```json
{"cmd":"spawn","tier":"medium","count":3,"viewer":"bob"}
{"cmd":"spawn","mob":"creeper","viewer":"bob"}
```
```
spawn tier=high viewer=bob source=bits
```
Can refuse with: `unknown_tier`, `tier_disabled`, `tier_list_empty`, `mob_not_allowed`,
`unknown_mob`, `spawn_failed`.

### spawn_passive

Passive animals from your **Passive mobs** list. Harmless.
A ready-made passive list: [Mob Lists](Mob-Lists#core-lists).

| Option | Values | Default |
|---|---|---|
| `mob` | a mob id on the passive list | random from the list |
| `count` (or `amount`) | 1 – **Most mobs per redeem** (5) | 1 |

Needs **Passive mobs** switched on (otherwise `tier_disabled`). Passive chat mobs count toward
**Most live chat mobs** and are removed by **Remove chat mobs**, until you tame one: then it's
yours (see [Taming](Mob-Lists#taming)).

Can refuse with: `tier_disabled`, `tier_list_empty`, `mob_not_allowed`, `unknown_mob`, `spawn_failed`.

---

## Inventory

Inventory effects only touch your 36 main slots (hotbar and backpack). Your armour and off-hand
are left alone, except by `swap_hands`.

### shuffle_hotbar

Mixes up the 9 hotbar slots. No options.

### shuffle_inventory

Mixes up all 36 main slots, hotbar included. No options.

### drop_held

Throws the item in your hand a little way in front of you (you can pick it up after 2 seconds).
No options. Can refuse with: `nothing_held`.

### swap_hands

Swaps what's in your main hand with your off-hand. Harmless. No options.

### junk_fill

Fills empty slots with random items from your **Junk items** list.

| Option | Values | Default |
|---|---|---|
| `count` | how many slots to fill at most (not clamped: 0 or less fills nothing) | all empty slots |

Can refuse with: `inventory_full` (also when `count` is 0 or less), `gift_list_empty`.

### rename_item

Renames the item in your hand to what the viewer typed (up to 40 characters). If they typed
nothing, it becomes "bob was here". Harmless.

| Option | Values | Default |
|---|---|---|
| `name`, or the viewer's message (`msg`, `message`, `userInput`, or text after `\|` in the line form) | any text | "*viewer* was here" |

```json
{"cmd":"rename_item","viewer":"bob","msg":"Bob's Favourite Pickaxe"}
```
Can refuse with: `nothing_held`.

### damage_tool

Wears down the tool in your hand. Never breaks it: it stops at 1 durability.

| Option | Values | Default |
|---|---|---|
| `amount` | percent of its full durability, 1–90 | 25 |

Can refuse with: `nothing_damageable`.

### steal_item

Takes one random stack from your 36 main slots and makes it disappear. Never takes totems of
undying, armour or the off-hand. **Dangerous**, because it can take something you need.
Can refuse with: `nothing_to_steal`.

### hotbar_lock

Locks you on your current hotbar slot: scrolling or pressing number keys snaps back. **Timed.**

| Option | Values | Default |
|---|---|---|
| `seconds` (or `duration`) | 1 – **Longest effect** (300) | 15 |

Can refuse with: `no_client`.

---

## Chaos

### weather

| Option | Values | Default |
|---|---|---|
| `type` (or `weather`) | `clear`, `rain`, `thunder` | random |
| `seconds` (or `duration`) | how long the weather lasts, 1 – **Longest effect** (300) | 300 |

`clear` and `rain` are Harmless; `thunder` is Annoying. Can refuse with: `unknown_weather`.

### time

Moves time **forward** to the next day, noon, night or midnight, like sleeping does. It never goes
back, so your day count never shrinks.

| Option | Values | Default |
|---|---|---|
| `to` (or `time`) | `day` (`morning`, `sunrise`), `noon`, `night` (`sunset`, `evening`), `midnight` | `night` |

`day` and `noon` are Harmless; `night` and `midnight` are Annoying. Can refuse with: `unknown_time`,
`no_clock` (shouldn't happen).

### lightning

A lightning bolt 3–5 blocks from you (it can still set things on fire or hit you if you're
unlucky). With `direct`, it strikes you.

| Option | Values | Default |
|---|---|---|
| `direct` | `1`, `true`, `yes`, `on`, `y` | off |

Dangerous; with `direct`, **Lethal**. (Lightning damage does not count toward `chat_damage`:
Minecraft doesn't record who made the bolt. TNT damage does count.)

### potion

A bad potion effect. **Timed.**

| Option | Values | Default |
|---|---|---|
| `effect` | Annoying: `slowness`, `mining_fatigue`, `nausea`, `blindness`, `hunger`, `weakness`, `glowing`, `darkness`, `bad_omen`, `unluck`, `infested`, `oozing`, `weaving`, `wind_charged`. Dangerous: `levitation`, `poison`. | random from the ones whose tier is on |
| `seconds` (or `duration`) | 1 – **Longest effect** (300) | 15 |
| `level` | 1–3 | 1 |

`infested`, `oozing`, `weaving` and `wind_charged` exist from Minecraft 1.20.5. Random picks skip
them on older versions; naming one there gives `unknown_effect`. Alias: `effect`.

```json
{"cmd":"potion","effect":"levitation","seconds":5,"viewer":"bob"}
```
Can refuse with: `effect_not_allowed`, `unknown_effect`, `tier_disabled`.

### launch

Throws you straight up.

| Option | Values | Default |
|---|---|---|
| `power` | 0.5–4 | 1.5 |

How high you go (standing still, then falling back to where you started):

| `power` | Height | Fall damage on landing |
|---|---|---|
| 0.5 | 1–2 blocks | none |
| 1 | 5–6 blocks | about 1½ hearts |
| 1.5 (default) | 11–12 blocks | about 4½ hearts |
| 2 | 19–20 blocks | about 8½ hearts |
| 2.5 | about 29 blocks | more than full health |
| 4 | about 60 blocks | more than full health |

It's in the **Dangerous** tier whatever the power, so think about the power you put in your
templates: `power` 2.5 and above can kill from full health. Water or a slow-falling potion saves you.

### random_tp

Teleports you to a random safe spot nearby (solid ground, no water, room to stand). In the Nether
it looks for a cave floor instead of the roof. Fall distance is reset.

| Option | Values | Default |
|---|---|---|
| `radius` | 8–256 blocks | 32 |

Alias: `teleport`. Can refuse with: `no_safe_spot` (nothing safe found in 32 tries).

### tnt

Lit TNT at your feet. **Lethal**: off unless you switch Lethal on (or it comes from bits; bits
still respect the switch and wait in the queue while it's off).

| Option | Values | Default |
|---|---|---|
| `fuse` | 1–10 seconds | 3 |

### creeper_hiss

The sound of a creeper about to blow, right behind you. Nothing actually happens. Harmless (the
streamer may disagree). Alias: `hiss`.

### hunger_drain

Takes away food points and all saturation.

| Option | Values | Default |
|---|---|---|
| `amount` | 1–20 food points (20 = the whole bar) | 10 |

### fire

Sets you on fire.

| Option | Values | Default |
|---|---|---|
| `seconds` | 1–8 | 4 |

### freeze

Very strong Slowness and Mining Fatigue: you can barely move or dig. **Timed.**

| Option | Values | Default |
|---|---|---|
| `seconds` (or `duration`) | 1 – **Longest effect** (300) | 8 |

### invert_mouse

Moving the mouse up looks down and the other way round. Your own setting comes back afterwards
(also if the game closes in the middle). **Timed.**

| Option | Values | Default |
|---|---|---|
| `seconds` (or `duration`) | 1 – **Longest effect** (300) | 20 |

Can refuse with: `no_client`.

### spin

Spins your view around and around. **Timed.**

| Option | Values | Default |
|---|---|---|
| `seconds` (or `duration`) | 1 – **Longest effect** (300) | 5 |

Can refuse with: `no_client`.

### slow_mouse

Turns your mouse sensitivity almost all the way down; your own setting comes back afterwards.
**Timed.**

| Option | Values | Default |
|---|---|---|
| `seconds` (or `duration`) | 1 – **Longest effect** (300) | 20 |

Can refuse with: `no_client`.

### title

Shows the viewer's message big in the middle of your screen for about 4 seconds, with
"— bob" underneath. Up to 60 characters. Harmless.

| Option | Values | Default |
|---|---|---|
| the message: `msg`, `message`, `userInput`, or text after `\|` in the line form | any text | *(required)* |

```json
{"cmd":"title","viewer":"bob","msg":"turn around"}
```
```
title viewer=bob | turn around
```
Can refuse with: `empty_message`.

---

## Effects that run longer than a moment

`buff`, `potion`, `hotbar_lock`, `freeze`, `invert_mouse`, `spin` and `slow_mouse` show a countdown
on the status line ("bob: freeze 6s"). If the same trick (`invert_mouse`, `spin`, `slow_mouse`,
`hotbar_lock`) is bought again while it's running, the time is extended to whichever ends later.

## Text from viewers

Text viewers type (for `title` and `rename_item`) is cleaned first: invisible control characters
and the `§` colour-code character are removed. Viewer names are cleaned the same way and cut to 32
characters; a missing name becomes "chat".
