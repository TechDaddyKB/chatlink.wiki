# Commands and Keys

**In short:** `/chatlink` shows what ChatLink is doing; `/chatlink test <effect>` tries any effect;
**F8** pauses chat, **F9** removes chat's mobs.

---

## Keys

Change them in **Options › Controls › Key Binds**, under **ChatLink**.

| Key | Default | What it does |
|---|---|---|
| **Pause / resume chat effects** | **F8** | The panic button. Pauses every chat effect at once; press again to resume. While paused, channel-point effects are refused (`paused`, so your bot refunds them) and bits effects stay in the queue. Your bot is told (`paused` / `resumed` event). |
| **Remove chat mobs** | **F9** | Removes every mob chat spawned, in every dimension. Your own animals, pets or golems chat gave you, and chat's mobs you've since tamed are left alone. |
| **Revive (chat revive mode)** | *not set* | Revives you yourself when you're waiting for a chat revive in hardcore. Give it a key if you want one. |

The pause also stays on if you leave the world: it's only cleared when you press F8 again, use
`/chatlink resume`, or your bot sends `resume`. It does reset when you restart the game.

## Commands

All commands start with `/chatlink`. They work **without cheats** (no need to "Allow commands").
They only work in a single-player world.

| Command | What it does |
|---|---|
| `/chatlink` or `/chatlink status` | Shows the connection, whether chat is paused, how many effects are on, the revive mode, the bits queue, waiting channel-point effects (and why each one waits), live chat mobs and the grace time left. |
| `/chatlink effects` | Lists all 34 effects with ✔ (chat may use it now) or ✘, its tier and a description. |
| `/chatlink config` | Opens the settings screen. |
| `/chatlink test <effect>` | Runs an effect on yourself right now. |
| `/chatlink test <effect> <options>` | Same, with options: `/chatlink test spawn tier=medium count=3` |
| `/chatlink queue` | Lists the queued bits effects (up to 15), with why each one is held. |
| `/chatlink queue fire` | Runs every queued effect that can run now, ignoring the gap between them. |
| `/chatlink queue clear` | Throws away everything in the queue. **There is no undo**, and your bot isn't told. |
| `/chatlink pause` | Same as F8 (pause). |
| `/chatlink resume` | Same as F8 (resume). |
| `/chatlink revive` | Revives you if you're waiting for a chat revive. |
| `/chatlink clearmobs` | Same as F9. |
| `/chatlink reconnect` | Hangs up and calls your bot again right now (handy after you restart the bot). It connects even if **Connect to the bot** is switched off. |
| `/chatlink stats` | Prints a few headline stats in chat (deaths, streaks, kills, closest call, last advancement, distance, diamonds, chat scoreboard, lifetime deaths and runs) and sends a full stats update to your bot. |

### About `/chatlink test`

`test` is for trying things out. It runs the effect **immediately** and skips most checks: the
safety rails, the danger tier switches, the effect switches, the pause and the queue. You're the
viewer (your player name is used).

It still needs a valid effect and options, and the **mob tier** switches still apply. So
`/chatlink test spawn mob=warden` is refused with `tier_disabled` until you switch the Boss tier on
(the warden is on the boss list, which is off by default), and `mob=` must name a mob on one of
your lists.

A test isn't a dry run: it counts in the chat scoreboard (`chat_effects`, helpers and
troublemakers, under your name), starts the gap between harmful effects, and sends a `result` to
your bot.

Options are written `name=value`, separated by spaces. Use quotes for spaces in a value:

```
/chatlink test give tier=rare
/chatlink test give item=diamond count=5
/chatlink test spawn mob=creeper count=2
/chatlink test potion effect=levitation seconds=5
/chatlink test weather type=thunder
/chatlink test time to=midnight
/chatlink test rename_item name="Old Faithful"
/chatlink test title msg="Hello world"
```

For `title` and `rename_item`, anything after a `|` is the text: `/chatlink test title | Hi chat!`

Tab completion lists the effect names on every version except 26.4 (see
[Minecraft Versions](Minecraft-Versions#264)).

### What your bot hears

- **F8**, `/chatlink pause` and `/chatlink resume` send a `paused` / `resumed` event with
  `"by":"streamer"`, and new `capabilities`.
- The **Revive** key and `/chatlink revive` send a `revive` event, like any revive.
- **F9**, `/chatlink clearmobs` and `/chatlink queue clear` send nothing. (The bot's own
  `clear_mobs` command gets a `result`.)

## The status line

The small line in the corner (top-left by default; change it in
[Settings › Feedback and HUD](Settings#feedback-and-hud)):

```
ChatLink ● live · bits 2 · waiting 1
bob: freeze 6s
amy: spin 3s
```

- `● live` (green), `◌ connecting…` (yellow), `○ offline, retry 23s` (red), `○ off` (grey).
- `· PAUSED` (orange) when chat is paused.
- `· bits 2`: two bits effects are queued.
- `· waiting 1`: one channel-point effect is waiting for a good moment.
- One line per effect that's still running, counting down.

It only shows while you're in a world. Press F1 to hide it along with the rest of the HUD.
Countdowns follow game time, so they stop while the game is paused.
