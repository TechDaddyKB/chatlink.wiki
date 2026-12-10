# How ChatLink Works

**In short:** your bot sends ChatLink a command, ChatLink decides whether it can run right now,
does it, and always answers with a result. Channel points can be refunded, so they may wait a bit
or be refused. Bits can't be refunded, so they are saved and always happen eventually.

---

## The two-way walkie-talkie

ChatLink and your bot talk over a **WebSocket**: a phone line that stays open. ChatLink dials
(it's the *client*), your bot picks up (it's the *server*). If the line drops (the bot restarts,
say), ChatLink redials by itself every 30 seconds, forever, and sends everything again once
it's back.

Messages are small pieces of text in **JSON**, a common way of writing data:

```json
{"cmd":"spawn","tier":"low","count":2,"viewer":"bob"}
```

That's "spawn 2 low-tier mobs, from bob". The [Message Reference](Message-Reference) has every
detail. You usually won't write these by hand: your bot fills them in from templates.

## What ChatLink sends your bot

- **Hello** when it connects: which mod version, which world, hardcore or not.
- **All your stats** when you open a world, and again after every reconnect. Every stat is
  always there, even if it's 0, so overlays never show a blank.
- **Changes** every 5 seconds, only what changed (nothing at all if nothing changed).
- **Events** the moment they happen: a death, a revive, a boss kill, an advancement, a new day,
  a new record streak, pause and resume.
- **What chat can do right now** ("capabilities"): which effects and tiers are on, and whether
  you paused chat. Sent on connect and whenever a setting or pause changes.
- **A result for every command:** `accepted`, `queued`, `done` or `refused`, with a reason.

[Stats and Events](Stats-and-Events) lists every number and event.

## Channel points versus bits

This is the most important idea in ChatLink.

| | Channel points | Bits (and other money) |
|---|---|---|
| Can the streamer refund it? | Yes, Twitch gives the points back | No, the money is spent |
| What ChatLink does if it can't run now | **Waits** up to 60 seconds, then **refuses**, so your bot refunds | **Saves it** and runs it later. Never lost, even if the game crashes. |
| Safety rails (grace periods, low health…) | **Apply** | **Skipped**: they paid, it happens |
| On/off switches for effects and tiers | Apply (refused if off) | Apply (held in the queue until you switch it on) |

### How ChatLink tells them apart

ChatLink calls a command **refundable** (channel points) or **not refundable** (bits). It decides
like this, in order:

1. If the command has `"refundable": true` or `false`, that wins.
2. Otherwise, if it has a `source`: anything containing `bit`, `cheer`, `tip` or `sub` means **not
   refundable**; anything containing `point` or `reward` means **refundable**.
3. Otherwise, if it carries a `redemptionId` (Twitch's id for one channel-point redeem), it's
   **refundable**.
4. Otherwise it's **not refundable**, and treated like bits.

So a command with no hints at all, like `{"cmd":"heal"}`, is treated like bits: queued and run.
To be explicit, add `"source":"points"` or `"source":"bits"`.

## What happens to a channel-point command

```
command arrives
   │
   ├─ no world open? .................... refused (no_world)
   ├─ unknown effect? ................... refused (unknown_effect)
   ├─ effect switched off? .............. refused (disabled)
   ├─ chat paused (F8)? ................. refused (paused)
   │
   └─ then, now and on every game tick until it's answered:
        1. are you ready? (in the world, game not paused, alive, no menu open)
              no → wait
        2. are the options valid and the tier switched on? (mob on a list, known item…)
              no → refused with the reason (waiting won't fix it)
        3. do the safety rails allow it?
              no → wait
        4. run it → done, or refused if it couldn't happen (empty hand, no safe spot…)

   "wait" → answered accepted ("waiting") the first time;
            still waiting after 60 s → refused (timeout_<why>) → your bot refunds
```

Because readiness is checked first, a command can wait and then still be refused, for example
`drop_held` that waited out a grace period and then found your hand empty.

While a command waits, the status line shows `· waiting 1`, and `/chatlink` lists what's waiting
and why.

**Good moments.** A channel-point effect waits while:

- the world is still loading (`no_player`), or the game is paused (`game_paused`);
- you're dead, spectating, or waiting for a revive (`player_dead`);
- a screen is open (inventory, chest, pause menu…) and **Wait while a menu is open** is on
  (`in_menu`);
- a [safety rail](#the-safety-rails) says no.

If the game is paused, waiting commands still time out on time (ChatLink keeps a clock running
outside the game for this), and come back as `timeout_game_paused`. If you leave the world while
commands are waiting, they're refused at once with `world_closed` (and refunded). With no world
open at all, channel-point commands are refused straight away with `no_world`.

## What happens to a bits command

```
command arrives
   ├─ unknown effect? ... refused (unknown_effect)
   └─ otherwise ......... queued: saved to disk, answered "queued"
                             │
             every 5 seconds the oldest one that can run, runs → done
```

The **bits queue** is a list saved in `config/chatlink/queue.json`. It survives crashes and
restarts. The queue is shared by all your worlds: a bit effect queued at the title screen runs in
the next world you open.

A queued effect is **held** (stays in the queue, keeps its place) while:

- you're not in a world, the game is paused, you're dead or spectating, or a menu is open with
  **Wait while a menu is open** on;
- chat is paused with F8;
- its effect, its danger tier, or its mob tier is switched off. Switch it on and it runs.

The safety rails don't apply to bits, so a bits effect is never held for grace periods, low health,
the gap between harmful effects or the chat-mob cap. (Bits spawns can take you past
**Most live chat mobs**.)

If a queued effect can never work, it's removed and answered `refused` with the reason: for
example `drop_held` when your hand is empty, or a mob, item or potion that isn't on your lists
(`mob_not_allowed`, `item_not_allowed`, `effect_not_allowed`). Nothing can refund bits, so your bot
might thank the viewer anyway or give them something else.

**Spacing and chaos mode.** One queued effect runs every **5 seconds**
([Bits: seconds between effects](Settings#queue-and-revive)). Turn on **Bits chaos mode** and
everything in the queue fires at once: great for a hype train.

`/chatlink queue` shows the queue, `/chatlink queue fire` runs everything that can run now, and
`/chatlink queue clear` throws the queue away.

## Danger tiers

Every effect has a **danger tier**. You choose which tiers chat may use.

| Tier | Colour in chat | Examples | Default |
|---|---|---|---|
| **Helpful** | green | heal, feed, gifts, buffs, pets | on |
| **Harmless** | yellow | weather, swap hands, fake creeper hiss, title, junk gifts | on |
| **Annoying** | gold | shuffles, bad potions, mouse tricks, night, thunder | on |
| **Dangerous** | red | lightning next to you, launch, random teleport, fire, stealing | on |
| **Lethal** | dark red | TNT at your feet, lightning that hits you | **off** |

Some effects change tier depending on what's asked: `weather type=thunder` is Annoying but
`type=clear` is Harmless; `lightning` is Dangerous, but `lightning direct=1` is Lethal. The
[Effects](Effects) page lists each one.

**Mobs are different.** Hostile mobs have their own four tiers, **low, medium, high and boss**,
each with its own switch and its own editable list of mobs (boss is off by default), and passive
mobs have one switch of their own. **Mob spawns only listen to these mob switches, not to the danger
tier switches above.** Turning off Lethal does not stop a boss; turning off the Boss tier does.

For the safety rails, a mob tier still counts as a danger tier: low and medium count as Annoying,
high as Dangerous, boss as Lethal, and passive mobs as Harmless. So a high-tier mob waits while
you're low on health, just like lightning does.

## The safety rails

The rails keep channel-point effects from ganging up on you. They never block bits effects. Each
one can be tuned in [Settings › Safety rails](Settings#safety-rails), and all of them can be
switched off at once.

| Rail | Holds | Default |
|---|---|---|
| **Grace after joining** | Annoying and worse, right after you load a world | 30 s |
| **Grace after revive/respawn** | Annoying and worse, right after a revive or a normal respawn | 30 s |
| **Grace after dimension change** | Annoying and worse, after the Nether or End portal | 10 s |
| **Grace after sleeping** | Annoying and worse, after you wake up | 5 s |
| **Low health** | Dangerous and Lethal, while your health is below 4 hearts | 8 half-hearts |
| **Falling** | Dangerous and Lethal, while you're falling more than 3 blocks | always |
| **Gap between harmful effects** | Annoying and worse, closer than this to the last harmful effect | 10 s |
| **Most live chat mobs** | Mob spawns, while this many chat mobs are alive | 30 |

A held effect waits (see above) and, if the rail is still in the way after 60 seconds, comes back
`refused` with `timeout_grace_join`, `timeout_low_health`, `timeout_cooldown` and so on.

## Feedback on your screen

When an effect runs you get (each can be switched off in [Settings](Settings#feedback-and-hud)):

- a **chat line**, like `[Chat] bob 2× Zombie`, coloured by danger tier, with `(bits)` after it
  for bits effects;
- a **toast**, a small pop-up in the top-right corner with the viewer's name;
- a **sound**: a high note for friendly effects, a low note for harmful ones;
- **name tags**: mobs chat spawns carry the viewer's name;
- **"Gift from bob"**: a lore line on gifted items.

The status line shows the connection, `· PAUSED`, `· bits 3` (queue length), `· waiting 1`, and a
countdown for every effect that lasts a while ("bob: freeze 6s"). The countdown follows game time
and stops while the game is paused; the mouse and hotbar tricks themselves run on real time, so
they can end while you're in the pause menu.

## Chat mobs are remembered

Mobs, TNT and lightning bolts that chat creates get an invisible tag with the viewer's name. That's
how ChatLink counts "damage done by chat" and "deaths caused by chat" from chat's mobs and TNT, and
which viewer's mob killed you. (Lightning damage can't be traced back: Minecraft doesn't record who
made a bolt.) It's also how **F9 / `/chatlink clearmobs`** removes only chat's things: its mobs
(hostile and passive), and any chat TNT that hasn't gone off yet, never your own animals. The tags
are saved with the mobs, so this still works after you reload the world. Pets and iron golems that
chat gives you are never removed by F9, and neither is a chat mob you tame: once it has an owner,
it's yours, so it no longer counts as chat's (not for F9, the live-mob limit or "damage by chat").
