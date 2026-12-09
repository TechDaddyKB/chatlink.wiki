# Stats and Events

**In short:** ChatLink sends about 200 numbers about your world (deaths, streaks, a kill count for
every mob, travel, mining, fun stats, a chat scoreboard), plus lifetime totals across all your
hardcore worlds, plus instant events for big moments.

---

## When stats are sent

| When | What | `scope` / `reason` |
|---|---|---|
| ChatLink connects while you're on the title screen | Lifetime stats only, `in_world: false` | `full` / `connect` |
| You open a world | Every stat | `full` / `join` |
| ChatLink reconnects while you're in a world | Every stat | `full` / `reconnect` |
| Your bot sends `get_all` (or `stats`) | Every stat | `full` / `request` |
| You type `/chatlink stats` | Every stat | `full` / `command` |
| Every 5 seconds while you play | Only what changed since last time; nothing if nothing changed | `delta` |
| Right after a death, boss kill, advancement or new day | The changes, without waiting for the 5 seconds | `delta` |

A **full** message always contains **every key below**, even when it's 0 or empty, so overlays and
bot variables are never missing. Your bot can also ask for one value: `{"cmd":"get","key":"deaths"}`.

## Units

- **Hearts** for health and damage: `2.5` means two and a half hearts. Rounded to one decimal.
- **Metres** (blocks) for distances.
- **Minutes** for `time_overworld_min` and friends; **seconds** for anything ending in `_s`.
- `play_time` and `menu_time` are text, like `3h 07m` or `42m`.
- A key that has nothing yet is an empty text `""` (for example `closest_call` before you've been
  hurt, `top_helper` before anyone helped).

---

## World stats

These describe the world that's open (a "run").

### Headline

| Key | What it is |
|---|---|
| `world` | The world's name |
| `hardcore` | `true` in a hardcore world |
| `deaths` | Deaths in this world (Minecraft's own death counter) |
| `day` | The in-game day: 0 on the first day, 1 after the first night… |
| `days_since_death` | In-game days since your last death in this world (since day 0 if you never died) |
| `longest_streak` | The most days you've gone without dying in this world |
| `revives` | How many times you were revived ([Hardcore and Revives](Hardcore-and-Revives)) |
| `awaiting_revive` | `true` while you're dead and waiting for chat to revive you |
| `paused` | `true` while chat effects are paused (F8) |
| `queue_len` | Bits effects waiting in the queue |

### Kills

| Key | What it is |
|---|---|
| `hostile_kills` | Monsters killed |
| `passive_kills` | Everything else you killed (animals, golems, villagers…) |
| `mob_kills` | Minecraft's own "mobs killed" counter |
| `player_kills` | Players killed |
| `bosses_killed` | Ender Dragon, Wither, Warden and Elder Guardian kills |
| `top_kill_mob` | The mob you've killed most, like `zombie` |
| `top_kill_count` | How many of it |
| `kills_<mob>` | **One key for every mob in your Minecraft version** (the list is made once per game session, from the first world you open): `kills_zombie`, `kills_creeper`, `kills_ender_dragon`… 0 until you kill one. Which mobs exist depends on your version ([Minecraft Versions](Minecraft-Versions)). Mobs from other mods are included too, like `kills_dragon` for `othermod:dragon`. |

### Combat and survival

| Key | What it is |
|---|---|
| `damage_dealt` | Damage you've dealt, in hearts |
| `damage_taken` | Damage you've taken, in hearts |
| `damage_blocked` | Damage your shield blocked, in hearts |
| `closest_call` | Your lowest health ever after a hit you survived, in hearts. `""` until you've been hurt. |
| `deadliest_mob` | The mob that has killed you most |
| `deadliest_mob_kills` | How many times it did |
| `last_death_cause` | The death message, like `TechDaddy was blown up by Creeper` |
| `last_death_killer` | What killed you, like `creeper` (empty for falls, lava…) |
| `last_death_x`, `last_death_y`, `last_death_z` | Where you last died (sent even with **Send coordinates** off) |
| `last_death_dim` | The dimension you last died in: `overworld`, `the_nether`, `the_end` |
| `totems_used` | Totems of undying used |
| `health`, `max_health` | Your health now, in hearts |
| `food` | Your food bar now, 0–20 |

### Travel

| Key | What it is |
|---|---|
| `dist_walk_m`, `dist_sprint_m`, `dist_crouch_m`, `dist_swim_m` | Metres on foot and swimming |
| `dist_walk_on_water_m`, `dist_walk_under_water_m`, `dist_climb_m`, `dist_fall_m`, `dist_fly_m` | Metres walking on and under water, climbing, falling, flying (creative/spectator flight) |
| `dist_elytra_m` | Metres gliding with an elytra |
| `dist_boat_m`, `dist_horse_m`, `dist_minecart_m`, `dist_pig_m`, `dist_strider_m` | Metres riding |
| `dist_happy_ghast_m` | Metres riding a happy ghast (always 0 before Minecraft 1.21.6) |
| `dist_nautilus_m` | Metres riding a nautilus (always 0 before Minecraft 1.21.11) |
| `dist_total_m` | All of the above added up |
| `dist_total_km` | The same in kilometres, one decimal |

### Exploring

| Key | What it is |
|---|---|
| `dimension` | Where you are: `overworld`, `the_nether`, `the_end` |
| `biome` | The biome you're standing in, like `plains` |
| `x`, `y`, `z` | Your position (empty with **Send coordinates** off) |
| `biomes_found` | Different biomes you've been in |
| `deepest_y`, `highest_y` | The lowest and highest height you've stood at |
| `time_overworld_min`, `time_nether_min`, `time_end_min` | Minutes spent in each dimension |

### Gathering and progress

| Key | What it is |
|---|---|
| `blocks_mined` | All blocks mined |
| `diamonds_mined` | Diamond ore (and deepslate diamond ore) mined |
| `debris_mined` | Ancient debris mined |
| `iron_mined` | Iron ore (and deepslate iron ore) mined |
| `items_crafted` | All items crafted |
| `food_eaten` | Food items eaten, plus cake slices |
| `animals_bred`, `fish_caught`, `trades`, `enchants` | Breeding, fishing, villager trades, enchanting |
| `adv_count` | Advancements you've earned (recipes don't count) |
| `adv_total` | Advancements there are to earn |
| `last_adv` | The name of your latest advancement |
| `xp_level` | Your XP level now |
| `play_time_s` | Time played in this world, seconds |
| `play_time` | The same as text, like `3h 07m` |

### Fun stats

| Key | What it is |
|---|---|
| `jumps`, `sleeps` | Jumps and nights slept in a bed |
| `times_on_fire` | Times you caught fire |
| `falls_survived` | Falls that hurt you but didn't kill you |
| `creeper_blasts_survived` | Creeper explosions that hurt you but didn't kill you |
| `menu_time_s`, `menu_time` | Time spent with a menu open (inventory, chests, pause…) |
| `cake_slices`, `chests_opened`, `items_dropped`, `bells_rung`, `records_played`, `villagers_talked`, `flowers_potted` | Exactly what they say |
| `crouch_time_s` | Seconds spent crouching |

### The chat scoreboard

| Key | What it is |
|---|---|
| `chat_effects` | Effects chat made happen |
| `chat_helpful` | Of those, the friendly ones (Helpful and Harmless) |
| `chat_harmful` | Of those, the harmful ones (Annoying and worse) |
| `chat_damage` | Damage chat's mobs and TNT did to you, in hearts |
| `chat_deaths` | Times chat's mobs or TNT killed you |
| `chat_mobs_killed` | Chat's mobs you killed |
| `top_troublemaker` | The viewer with the most harmful effects |
| `top_helper` | The viewer with the most friendly effects |

---

## Lifetime stats

ChatLink remembers every world you've played ("runs") in `config/chatlink/profile.json`, outside
any world. Lifetime stats add up all **counted** runs: hardcore worlds always count; survival worlds
count only with [Count non-hardcore worlds](Settings#connection) on. Whether a world counts is
decided each time you open it. Lifetime stats are sent with every full update, even from the title
screen.

| Key | What it is |
|---|---|
| `life_runs` | How many worlds count |
| `best_streak_ever` | The longest streak in any counted world |
| `best_streak_world` | Which world that was |
| `life_<key>` | The total over all counted worlds, for each of these: `adv_count`, `animals_bred`, `biomes_found`, `blocks_mined`, `bosses_killed`, `chat_damage`, `chat_deaths`, `chat_effects`, `chat_mobs_killed`, `creeper_blasts_survived`, `damage_dealt`, `damage_taken`, `deaths`, `debris_mined`, `diamonds_mined`, `dist_boat_m`, `dist_elytra_m`, `dist_fall_m`, `dist_horse_m`, `dist_sprint_m`, `dist_swim_m`, `dist_total_m`, `dist_walk_m`, `enchants`, `falls_survived`, `fish_caught`, `food_eaten`, `hostile_kills`, `items_crafted`, `jumps`, `menu_time_s`, `mob_kills`, `passive_kills`, `play_time_s`, `player_kills`, `revives`, `sleeps`, `times_on_fire`, `totems_used`, `trades` |

So `life_deaths` is your deaths across every hardcore world, and `life_play_time_s` is how long
you've played them all.

---

## Events

Events are sent the moment something happens, as `{"type":"event","event":"<name>", …}`.

| Event | When | Extra fields |
|---|---|---|
| `death` | You die (including deaths cancelled by revive in place) | `cause` (death message), `killer` (mob id or empty), `by_chat` (true if chat's mob or TNT did it), `viewer` (whose), `x`, `y`, `z`, `dimension`, `day`, `streak_lost` (days you'd survived), `longest_streak`, `deaths`, `hardcore`, `revive_mode` |
| `awaiting_revive` | In chat revive mode, after a hardcore death, and when you open a world in which you're still waiting | `deaths` |
| `revive` | You're revived | `mode` (`auto`, `chat`, `in_place`), `by` (viewer, `streamer` or `auto`), `revives`, `deaths` |
| `new_day` | A new in-game day starts | `day`, `days_since_death`, `longest_streak` |
| `record` | Your days without dying just passed your best ever (once per life) | `days`, `previous_best` |
| `boss_kill` | You kill the Ender Dragon, Wither, Warden or Elder Guardian | `boss` (id), `name`, `by_chat` (true if chat spawned it) |
| `advancement` | You earn an advancement (not recipes) | `name`, `id` (like `minecraft:story/mine_diamond`), `kind` (`task`, `goal` or `challenge`) |
| `paused` / `resumed` | Chat effects paused or resumed | `by` (`streamer` for F8 or the command; otherwise the viewer name the bot sent, or `chat` if it came while no world was open) |
| `world_closed` | You leave the world | `world` |

The `record` event only fires in worlds that count toward lifetime stats, and only when there's an
earlier best streak to beat.

## How a "day" is counted

A day is Minecraft's own day clock (every 20 minutes of play, or a night skipped by sleeping or the
`time` effect). `days_since_death` counts these from your last death. Revives don't reset it; the
death before them already did.
