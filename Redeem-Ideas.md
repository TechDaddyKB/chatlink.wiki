# Redeem Ideas

**In short:** ready-to-paste ideas for channel-point rewards, bits, Power-ups and other events,
plus chat commands, overlays and whole stream formats. Prices are only suggestions: start cheap,
watch what chat loves, adjust.

---

## How to use the templates

The templates below are written for **Cuebot** (`%user%`, `%rewardId%`, `%redemptionId%`,
`%userInput%`). Put them in a **Custom server: send message** step (server `ChatLink`); see
[Using with Cuebot](Using-with-Cuebot#4-turn-a-channel-point-reward-into-an-effect).

For **Streamer.bot**, use the C# from [Using with Streamer.bot](Using-with-Streamer.bot) and copy
the fields (`cmd`, `tier`, `count`…) into the `JObject`.

**Channel-point template** (refundable; keep `rewardId` and `redemptionId`):

```
{"cmd":"EFFECT", …options…, "viewer":"%user%","source":"points","rewardId":"%rewardId%","redemptionId":"%redemptionId%"}
```

**Bits / Power-up / sub / raid template** (not refundable; always happens):

```
{"cmd":"EFFECT", …options…, "viewer":"%user%","source":"bits"}
```

If a viewer types text, add `,"msg":"%userInput%"` **at the very end**.

---

## Channel-point rewards

### Cheap and friendly (100–1,000 points)

| Reward | Template (options part) | Why it's fun |
|---|---|---|
| **Snack Time** | `"cmd":"feed"` | Helps; viewers feel like heroes |
| **Medic!** | `"cmd":"heal"` | Clutch saves in hardcore |
| **Care Package** | `"cmd":"give","tier":"useful"` | Random torches, food, iron… |
| **Junk Mail** | `"cmd":"give","tier":"junk"` | 16 dirt nobody asked for |
| **Fresh Paint** | `"cmd":"rename_item"` + `"msg":"%userInput%"` (user input on) | Your pickaxe is now "bob's toothbrush" |
| **Say It Big** | `"cmd":"title"` + `"msg":"%userInput%"` (user input on) | A message across your screen |
| **Weather Report** | `"cmd":"weather","type":"rain"` | Moody |
| **Good Morning** | `"cmd":"time","to":"day"` | Skip a scary night |
| **Farm Animal** | `"cmd":"spawn_passive"` | A random friendly animal named after the viewer |
| **Good Boy** | `"cmd":"pet","mob":"wolf"` | A tamed dog with the viewer's name |
| **Hiss** | `"cmd":"creeper_hiss"` | Pure jump-scare, no damage |
| **Hands Swap** | `"cmd":"swap_hands"` | Torch in the wrong hand |

### Annoying (1,000–5,000 points)

| Reward | Template | Why it's fun |
|---|---|---|
| **Hotbar Chaos** | `"cmd":"shuffle_hotbar"` | Your sword is now a dirt block |
| **Inventory Tornado** | `"cmd":"shuffle_inventory"` | Find your pickaxe |
| **Butterfingers** | `"cmd":"drop_held"` | Drops what you're holding |
| **Spam Mail** | `"cmd":"junk_fill","count":10` | 10 slots of junk |
| **Upside Down** | `"cmd":"invert_mouse","seconds":20` | Inverted mouse |
| **Dizzy** | `"cmd":"spin","seconds":5` | Spins your view |
| **Molasses Mouse** | `"cmd":"slow_mouse","seconds":20` | Barely move your camera |
| **Stuck Slot** | `"cmd":"hotbar_lock","seconds":15` | Can't switch items |
| **Brain Freeze** | `"cmd":"freeze","seconds":8` | Can barely move |
| **Bad Potion** | `"cmd":"potion"` | Random curse |
| **Night Falls** | `"cmd":"time","to":"night"` | Here come the monsters |
| **Storm Chaser** | `"cmd":"weather","type":"thunder"` | Dark and loud |
| **Zombie Delivery** | `"cmd":"spawn","tier":"low","count":2` | Two low-tier mobs |
| **Elite Squad** | `"cmd":"spawn","tier":"medium","count":3` | Three medium mobs |
| **Creeper Gift** | `"cmd":"spawn","mob":"creeper"` | Exactly one creeper, with the viewer's name |
| **Hungry** | `"cmd":"hunger_drain","amount":10` | Time to eat |
| **Wear and Tear** | `"cmd":"damage_tool","amount":25` | Hurts your tool, never breaks it |

### Dangerous (5,000+ points)

| Reward | Template | Why it's fun |
|---|---|---|
| **Smite** | `"cmd":"lightning"` | Lightning right next to you |
| **Yeet** | `"cmd":"launch","power":2` | Up you go; mind the landing |
| **Wrong Turn** | `"cmd":"random_tp","radius":64` | Somewhere new |
| **Hot Feet** | `"cmd":"fire","seconds":3` | On fire |
| **Pickpocket** | `"cmd":"steal_item"` | A stack disappears |
| **Floaty** | `"cmd":"potion","effect":"levitation","seconds":5` | Up, then down… |

The [safety rails](How-ChatLink-Works#the-safety-rails) hold these while you're low on health,
falling or just respawned, and refund them if the moment doesn't come within 60 seconds. (Low and
medium mobs count as Annoying, so they only wait for grace periods and the gap between harmful
effects; high-tier mobs count as Dangerous.)

### Helpful (expensive on purpose)

| Reward | Template |
|---|---|
| **Diamond Drop** | `"cmd":"give","tier":"rare"` |
| **Bodyguard** | `"cmd":"golem"` |
| **Night Eyes** | `"cmd":"buff","effect":"night_vision","seconds":300` |
| **Super Speed** | `"cmd":"buff","effect":"speed","level":2,"seconds":60` |
| **Mr. Fix-It** | `"cmd":"repair_tool"` |
| **XP Boost** | `"cmd":"xp","levels":10` |
| **Second Chance** (hardcore, CHAT revive mode) | `"cmd":"revive"` |

**Second Chance** is refunded automatically if nobody needs reviving. You could keep it switched
off and switch it on with your bot when ChatLink sends the `awaiting_revive` event.

---

## Bits

Bits can't be refunded, so ChatLink queues them and they always happen (even if you're in a menu
or dead at the time; they wait). Use your bot's minimum/maximum bits settings to give each range its
own effect:

| Bits | Effect | Template (options part) |
|---|---|---|
| 1–99 | A friendly animal | `"cmd":"spawn_passive"` |
| 100–299 | A low-tier mob | `"cmd":"spawn","tier":"low"` |
| 300–499 | A random bad potion | `"cmd":"potion"` |
| 500–999 | Medium-tier pack | `"cmd":"spawn","tier":"medium","count":2` |
| 1,000–2,499 | High-tier mob | `"cmd":"spawn","tier":"high"` |
| 2,500–4,999 | Lightning strike on you | `"cmd":"lightning","direct":1` (Lethal must be on) |
| 5,000+ | TNT | `"cmd":"tnt","fuse":4` (Lethal must be on) |
| 10,000+ | A boss | `"cmd":"spawn","tier":"boss"` (Boss tier must be on) |

Effects whose switch is off wait in the queue until you switch them on: that's how you can let chat
"pre-order" TNT that only goes off when you decide (switch Lethal on), or clear them with
`/chatlink queue clear`.

### Hype trains

Switch **Bits chaos mode** on (Settings › Queue & revive) and everything queued fires at once.
There's no bot command for this setting, so flip it yourself when the hype train starts, and back
off when it ends.

---

## Twitch Power-ups

Power-ups are rewards bought with bits, made on your Twitch dashboard. Cuebot's **Custom power-up
redemption** trigger starts an action for each. Treat them like bits:

| Power-up | Template (options part) |
|---|---|
| **Gift from Above** | `"cmd":"give","tier":"rare"` |
| **Summon a Friend** | `"cmd":"spawn","mob":"%userInput%"` (with user input: the viewer names a mob from your lists) |
| **Chaos Ticket** | `"cmd":"random_tp","radius":128` |
| **Screen Shout** | `"cmd":"title"` + `"msg":"%userInput%"` |

A mob name that isn't on your lists (or a typo, or "wither skeleton" instead of `wither_skeleton`)
comes back `refused` with `mob_not_allowed`; there's nothing to refund, so have your bot reply with
the allowed mobs.

---

## Subs, gift subs, raids, follows

| Event | Idea | Template (options part) |
|---|---|---|
| New sub | A pet named after them | `"cmd":"pet","mob":"cat","source":"bits"` |
| Gift subs (×5) | One mob per sub | `"cmd":"spawn","tier":"low","count":5,"source":"bits"` |
| Raid | The raiders arrive (the raiding streamer is the viewer) | `"cmd":"spawn","tier":"medium","count":3,"source":"bits"` |
| Follow | Something small and harmless | `"cmd":"spawn_passive","mob":"chicken","source":"bits"` |
| First chatter | A welcome gift | `"cmd":"give","tier":"junk","source":"bits"` |

(For non-bits events, `"source":"bits"` simply means "can't be refunded, always do it".)

---

## Chat command ideas

All use globals from the [Stats](Stats-and-Events) (Cuebot and Streamer.bot: `~mc_<key>~`).

| Command | Reply |
|---|---|
| `!deaths` | `Died ~mc_deaths~ times this run, ~mc_life_deaths~ across all runs.` |
| `!streak` | `~mc_days_since_death~ days without dying. Best this run: ~mc_longest_streak~. Best ever: ~mc_best_streak_ever~ (~mc_best_streak_world~).` |
| `!day` | `It's day ~mc_day~.` |
| `!kills` | `~mc_hostile_kills~ monsters and ~mc_passive_kills~ others. Favourite target: ~mc_top_kill_mob~ (~mc_top_kill_count~).` |
| `!creepers` | `~mc_kills_creeper~ creepers sent home.` |
| `!lastdeath` | `~mc_last_death_cause~` |
| `!nemesis` | `~mc_deadliest_mob~ has killed me ~mc_deadliest_mob_kills~ times.` |
| `!closecall` | `Lowest health survived: ~mc_closest_call~ hearts.` |
| `!diamonds` | `~mc_diamonds_mined~ diamonds, ~mc_debris_mined~ ancient debris.` |
| `!travel` | `~mc_dist_total_km~ km travelled, ~mc_dist_elytra_m~ m flying.` |
| `!adv` | `~mc_adv_count~ / ~mc_adv_total~ advancements. Latest: ~mc_last_adv~.` |
| `!playtime` | `~mc_play_time~ in this world, ~mc_menu_time~ of it in menus.` |
| `!chaos` | `Chat did ~mc_chat_effects~ things (~mc_chat_harmful~ mean ones), dealt ~mc_chat_damage~ hearts and killed me ~mc_chat_deaths~ times.` |
| `!troublemaker` | `Top troublemaker: ~mc_top_troublemaker~. Top helper: ~mc_top_helper~.` |
| `!where` | `In the ~mc_dimension~, in a ~mc_biome~.` |
| `!fun` | `~mc_jumps~ jumps, ~mc_times_on_fire~ times on fire, ~mc_falls_survived~ falls survived.` |
| `!canchat` (Cuebot) | `Chat can use ~mc_cap_effect_count~ effects right now. Paused: ~mc_cap_paused~.` |

---

## Overlay ideas

- A **death counter** (`~mc_deaths~`) and a **streak counter** (`~mc_days_since_death~` days).
- **Record watch**: "Best ever ~mc_best_streak_ever~ days", flashing when the `record` event fires.
- A **"last killed by"** card that updates on the `death` event.
- A **chat scoreboard**: top troublemaker, top helper, chat damage, chat deaths.
- A **mob tally** for the mob of the day: `~mc_kills_enderman~ / 50 endermen`.
- A **queue light** showing `~mc_queue_len~` bits effects still coming.
- A **paused badge** while `~mc_cap_paused~` is true.

---

## Whole stream formats

- **Chat vs. Streamer:** every channel-point reward is harmful; every death is a point for chat.
  Show `~mc_chat_deaths~` against `~mc_days_since_death~`.
- **Revive economy:** hardcore with **CHAT** revive mode. The only way back is the "Second Chance"
  reward, or a big cheer while `~mc_awaiting_revive~` is true (a bits revive when nobody's waiting
  is wasted). Raise the price after every death.
- **Mob of the day:** put only one mob in the low list (say, `creeper`) for a day, and track
  `~mc_kills_creeper~`.
- **Pre-order chaos:** leave Lethal off, let chat buy TNT with bits all stream (it waits in the
  queue), and switch Lethal on for the last ten minutes.
- **Gift-only run:** switch off the Annoying, Dangerous and Lethal tiers **and** the low, medium,
  high and boss mob tiers (mobs ignore the danger tiers); chat can only help. A wholesome co-op
  hardcore.
- **Speedrun saboteurs:** a speedrun where chat may buy `random_tp`, `time to=night` and
  `shuffle_inventory`, and every refund shows how often your rails saved you.
