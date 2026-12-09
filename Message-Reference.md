# Message Reference

**In short:** everything ChatLink and your bot say to each other. Read this if you write your own
bot code, templates or scripts. Cuebot and Streamer.bot users mostly need
[Using with Cuebot](Using-with-Cuebot) or [Using with Streamer.bot](Using-with-Streamer.bot).

---

## The connection

- Your bot runs a **WebSocket server**; ChatLink connects to it as a **client**. The address is
  the [Bot address](Settings#connection) setting, `ws://127.0.0.1:9000/` by default. Plain `ws://`
  and secure `wss://` both work.
- There's no login or password, and no ping/keep-alive is needed.
- One message is one WebSocket **text** frame. A command may be at most **16,384 characters**
  (longer ones are refused with `too_long`, from ChatLink 0.3.2; real commands are a few hundred
  characters at most).
- If the connection can't be made or drops, ChatLink waits **Retry every** seconds (30) and calls
  again, forever. After every successful connect it sends `hello`, `capabilities` and a full
  `stats`.
- ChatLink sends **flat JSON objects**: no nesting, every value is a text, number or true/false.
  This makes it easy to read single values with tools like JSONPath (`$.deaths`).

---

## Sending commands to ChatLink

### JSON form

```json
{"cmd":"spawn","tier":"medium","count":2,"viewer":"bob","rewardId":"…","redemptionId":"…"}
```

### Line form

The same thing as one line of text, handy when your bot can't build JSON:

```
spawn tier=medium count=2 viewer=bob rewardId=… redemptionId=…
```

The first word is the command. Then `name=value` pairs, separated by spaces. Put a value with
spaces in quotes: `name="Old Faithful"` (or single quotes). Anything after a `|` is the free text
(the viewer's message):

```
title viewer=bob | look behind you
```

### Broken JSON is fine

Many bots paste values into a JSON template without escaping them. A viewer named `"Bob"` or a
message with quotes then breaks the JSON. ChatLink handles this:

1. It first reads the text as (lenient) JSON.
2. If that fails, it pulls out each `"key": value` pair, where a value only ends at the next real
   key or the closing `}`, so quotes inside a message survive.
3. If the text doesn't start with `{`, it reads the line form.

So this still works, and the title shows `he said "hi" to me`:

```
{"cmd":"title","viewer":"bob","msg":"he said "hi" to me"}
```

**Tip:** put free text (`msg`) **last** in your template. That's where broken quotes do the least
harm.

If nothing can be read, ChatLink answers `result` / `refused` / `parse` (or `too_long` for a
command over 16,384 characters) and, if it can spot them
in the text, includes the `redemptionId` and `rewardId`, with `"refundable": true` when there's a
redemption id, so your bot can still refund. (On the title screen it answers with an `error`
message instead, without the ids.)

### Fields every command may have

Field names don't care about capital letters.

| Field | Meaning |
|---|---|
| `cmd` (or `command`, or `effect_id`) | **Required.** An [effect id](Effects) or a control command (below). |
| `viewer` (or `user`, or `username`) | Who's responsible. Shown in game. Default `chat`. |
| `msg` (or `message`, or `userInput`) | Free text the viewer typed (for `title`, `rename_item`). |
| `refundable` | `true`/`false`. Says whether this can be refunded ([channel points or bits](How-ChatLink-Works#channel-points-versus-bits)). |
| `source` | A hint if `refundable` is missing: `bits`, `cheer`, `tip`, `sub` → not refundable; `points`, `reward` → refundable. |
| `rewardId`, `redemptionId` | Twitch's ids for a channel-point redeem. Sent back in the result so your bot can refund or complete it. A `redemptionId` without `refundable` or `source` means refundable. **Careful:** if your template's redemption id comes through empty and there's no `refundable` or `source`, the command counts as bits and is queued. Adding `"source":"points"` to channel-point templates avoids that. |
| `reqId` | Any id you choose. Sent back in the answer so you can match answers to questions. |
| *effect options* | `tier`, `count`, `mob`, `item`, `seconds`… see [Effects](Effects). |

Values that look like `true` are `1`, `true`, `yes`, `on` and `y`.

### Control commands

| Command | Does | Answer |
|---|---|---|
| `ping` | Checks the line | `pong` with your `reqId` and `in_world` |
| `hello` | Asks who's there | `hello` |
| `capabilities` | Asks what chat can do now | `capabilities` |
| `get_all` (or `stats`) | Asks for every stat | `stats` (full) |
| `get` with `key` (or `stat`, in a world) | Asks for one stat: `{"cmd":"get","key":"deaths","reqId":"q1"}` | `stat` |
| `pause` | Pauses chat effects, like F8 | `event` `paused` and `capabilities` (nothing if already paused) |
| `resume` | Resumes them | `event` `resumed` and `capabilities` (nothing if not paused) |
| `clear_mobs` | Removes chat's mobs, like F9 | `result` `done`, detail "removed 3 chat mobs" |
| `revive` | Revives you in CHAT revive mode | `result` `done` or `refused` ([Hardcore and Revives](Hardcore-and-Revives)) |

Anything else is treated as an [effect](Effects).

### Outside a world

On the title screen (or while a world is loading), ChatLink still answers: `ping`, `hello`,
`capabilities`, `get_all` (lifetime stats), `get` (lifetime stats only, with `key`), `pause` and
`resume` all work. (A `pause`/`resume` from here always reports `"by":"chat"`.) Effects are
answered like this:

- channel points → `refused` with `no_world` (your bot refunds);
- bits → `queued` with `"reason":"no_world"`; they run once you're in a world;
- unknown effect → `refused` with `unknown_effect`.

`clear_mobs` and `revive` need a world: outside one they're answered `refused` with `unknown_effect`.

---

## Messages ChatLink sends

Every message has `"type"` and `"v":1` (the protocol version).

### `hello`

```json
{"type":"hello","v":1,"mod":"chatlink","mod_version":"0.3.1","in_world":true,
 "world":"My Hardcore","hardcore":true,"revive_mode":"chat"}
```

### `capabilities`

What chat can do right now. Sent on connect, when you join a world, after the settings screen
closes, and when chat is paused or resumed.

| Field | Meaning |
|---|---|
| `paused` | Chat effects paused (F8) |
| `in_world` | A world is open |
| `effects` | Comma-separated ids chat may use now: `give,heal,feed,…` |
| `effect_count` | How many |
| `tiers` | Danger tiers that are on: `helpful,harmless,annoying,dangerous` |
| `mob_tiers` | Mob tiers that are on: `low,medium,high` |
| `passive_mobs` | Passive mobs on |
| `tier_<tier>` | One true/false per danger tier: `tier_lethal` |
| `mob_<tier>` | One per mob tier: `mob_boss` |
| `fx_<effect>` | One per effect, true if chat may use it now: `fx_tnt` |
| `queue_len` | Bits effects queued |

An effect counts as usable when its switch is on and its **base** tier is on (for `spawn`: at least
one hostile tier on; for `spawn_passive`: passive mobs on). The base tier is the one
`/chatlink effects` shows. Some effects change tier with their options, so `fx_` is a guide, not a
promise:

| Effect | Base tier | Can also run as |
|---|---|---|
| `give` | Harmless | Helpful (useful and rare gifts) |
| `weather` | Harmless | Annoying (thunder) |
| `time` | Harmless | Annoying (night, midnight) |
| `potion` | Annoying | Dangerous (levitation, poison) |
| `lightning` | Dangerous | Lethal (`direct`) |

For example, with Harmless off and Helpful on, `fx_give` is false, yet a `give tier=rare` still runs.

### `stats`

```json
{"type":"stats","v":1,"scope":"full","reason":"join","in_world":true,"world":"My Hardcore",
 "deaths":3,"day":41,"days_since_death":12, … ,"kills_zombie":118, … ,"life_deaths":27}
```

`scope` is `full` (every key, with a `reason`: `connect`, `join`, `reconnect`, `request`,
`command`) or `delta` (only what changed). Full messages from the title screen have
`"in_world":false` and only lifetime keys. All keys: [Stats and Events](Stats-and-Events).

### `event`

```json
{"type":"event","v":1,"event":"death","cause":"TechDaddy was slain by Zombie","killer":"zombie",
 "by_chat":true,"viewer":"bob","x":120,"y":64,"z":-33,"dimension":"overworld","day":41,
 "streak_lost":12,"longest_streak":19,"deaths":4,"hardcore":true,"revive_mode":"chat"}
```

All events and their fields: [Stats and Events › Events](Stats-and-Events#events).

### `result`

The answer to every effect, `clear_mobs` and `revive`.

| Field | Meaning |
|---|---|
| `status` | `accepted` (channel points, waiting for a good moment), `queued` (bits, saved), `done` (it happened), `refused` (it won't happen) |
| `effect` | The command as you sent it, in lower case (`spawn`, or an alias) |
| `viewer` | As sent (`chat` if none) |
| `refundable` | `true` for channel points |
| `rewardId`, `redemptionId`, `reqId` | As sent, so your bot can find the redeem |
| `reason` | Why it's refused or waiting (below). Empty for `done`. |
| `detail` | What happened, like `2× Zombie`, `gave 8× Bread`, `healed you fully` (for `accepted`: `waiting`) |
| `tier` | The danger tier it ran (or was refused) at, like `annoying`. Empty when not known. |
| `queue_len` | Bits effects in the queue after this |

```json
{"type":"result","v":1,"status":"done","effect":"spawn","viewer":"bob","refundable":true,
 "rewardId":"…","redemptionId":"…","reqId":"","reason":"","detail":"2× Zombie","tier":"annoying","queue_len":0}
```

**What to do with a result:**

| Status | Channel points | Bits |
|---|---|---|
| `accepted` | Wait; a `done` or `refused` follows within **Points: wait up to** seconds | (doesn't happen) |
| `queued` | (doesn't happen, unless sent with `"refundable":false`) | Thank the viewer; `done` follows when it runs |
| `done` | Mark the redeem **fulfilled** (it can't be refunded any more) | It happened |
| `refused` | **Refund** the redeem | Nothing to refund; tell the viewer, or give them something else |

A channel-point command gets two results when it waits: `accepted`, then `done` or `refused` (also
when you leave the world: `refused` with `world_closed`). A bits command gets `queued`, then later
`done` (or `refused` if it turned out impossible). A bits command thrown away with
`/chatlink queue clear` gets no further result.

Results sent while no world is open are shorter: no `detail` or `tier`, and refusals have no
`queue_len`.

### `stat`

```json
{"type":"stat","v":1,"key":"deaths","value":3,"found":true,"reqId":"q1","viewer":"chat","in_world":true}
```

`found` is `false` (and `value` empty) for a key that doesn't exist. (`viewer` is only there when
a world is open.)

### `pong`

```json
{"type":"pong","v":1,"reqId":"p1","in_world":true}
```

### `error`

Only on the title screen, when a message couldn't be read at all:
`{"type":"error","v":1,"reason":"parse","raw":"…"}` (`reason` is `too_long` for a message over
16,384 characters). In a world, the same problem comes back as a
`result` with reason `parse`.

---

## Every reason

### Refused: it won't happen

| Reason | Meaning |
|---|---|
| `parse` | The message couldn't be read |
| `too_long` | The message is longer than 16,384 characters (ChatLink 0.3.2 and newer) |
| `unknown_effect` | No effect has that id; or a potion effect that doesn't exist in this Minecraft version |
| `disabled` | The effect is switched off |
| `paused` | Chat effects are paused (F8) |
| `tier_disabled` | The danger tier, mob tier, or passive-mob switch is off |
| `no_world` | Channel points sent while no world is open |
| `mob_not_allowed` | `mob=` names a mob that isn't on your lists (`spawn` looks only at the four hostile lists, `spawn_passive` only at the passive list) |
| `item_not_allowed` | `item=` names an item that's on none of your gift lists |
| `effect_not_allowed` | `effect=` names a potion effect that isn't on the buff or bad-potion list |
| `unknown_tier` | `tier=` isn't low/medium/high/boss |
| `tier_list_empty` | The mob list for that tier is empty (or has no mob that exists in this version) |
| `unknown_mob` | The mob id doesn't exist |
| `unknown_item` | The item id doesn't exist |
| `gift_list_empty` | The gift list (or the junk list for `junk_fill`) is empty |
| `unknown_pet` | `pet` with something other than wolf/dog/cat/parrot |
| `unknown_weather` | `weather` with something other than clear/rain/thunder |
| `unknown_time` | `time` with an unknown time of day |
| `spawn_failed` | Minecraft wouldn't create the mob (for example one that's switched off in this world) |
| `nothing_held` | `drop_held` / `rename_item` with an empty hand |
| `nothing_to_repair` | No damaged item to repair |
| `nothing_damageable` | `damage_tool` without a tool in hand |
| `nothing_to_steal` | Nothing in the inventory to steal |
| `inventory_full` | `junk_fill` found no empty slot |
| `no_safe_spot` | `random_tp` found nowhere safe |
| `empty_message` | `title` without text |
| `no_client` | A screen trick without the game window (only possible on a server) |
| `no_clock` | `time` couldn't find the world clock (shouldn't happen) |
| `not_awaiting_revive` | `revive` when nobody is waiting for one |
| `world_closed` | You left the world while this channel-point command was waiting |
| `no_player` | No player in the world yet |
| `error` | Something went wrong inside ChatLink (it's written to the game log) |
| `timeout_<why>` | A channel-point effect waited too long; `<why>` is the last wait reason, like `timeout_low_health` or `timeout_game_paused` |

### Waiting: it will happen when it can

These come with `accepted` (and, prefixed with `timeout_`, with a final `refused`).

| Reason | Meaning |
|---|---|
| `no_player` | Not in a world yet |
| `game_paused` | The game is paused |
| `player_dead` | You're dead, spectating, or waiting for a revive |
| `in_menu` | A screen is open (with **Wait while a menu is open** on) |
| `grace_join`, `grace_respawn`, `grace_revive`, `grace_dimension`, `grace_sleep` | A grace period is running |
| `low_health` | Your health is under the **Low health** setting |
| `falling` | You're falling (more than 3 blocks) |
| `cooldown` | Too soon after the last harmful effect |
| `mob_cap` | Too many chat mobs alive |

**Why a bits effect is held** (shown by `/chatlink queue`): `no_player`, `game_paused`,
`player_dead`, `in_menu`, `paused` (F8), `disabled` (effect off) or `tier_disabled` (danger tier or
mob tier off). The safety rails never hold bits.
