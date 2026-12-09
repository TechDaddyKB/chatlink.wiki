# Using with Cuebot

**In short:** make a custom WebSocket server called **ChatLink** on port 9000, import the ready-made
ChatLink actions, switch them on, and point your rewards at the server. Cuebot then shows every
stat as `~mc_<name>~`, refunds what ChatLink refuses, and comes with 39 test actions.

[Cuebot](https://techdaddydigital.com/cuebot/) is a free streaming bot for Windows and Linux made by
Tech Daddy Digital, the makers of ChatLink. This page was written against Cuebot 1.1.

---

## 1. Make the ChatLink server

1. In Cuebot, go to **Apps › Servers**.
2. Open the **Custom WebSocket servers** card and click **+ Server**.
3. **Name:** `ChatLink`. **Port:** `9000`.
4. Tick **Start with Cuebot**, then click **Start / stop** to start it now.

Cuebot's servers only listen on this computer (`127.0.0.1`), which is exactly what ChatLink calls
by default. If you pick another port, change ChatLink's [Bot address](Settings#connection) to
match, like `ws://127.0.0.1:9100/`.

## 2. Import the ChatLink actions

1. Download [`chatlink-actions.cuebot`](https://github.com/TechDaddyKB/chatlink/raw/main/cuebot/chatlink-actions.cuebot)
   (right-click › Save link as…).
2. In Cuebot, open the **Import / Export** page (under **Settings**), tab **Import**.
3. Click **Open file…** and choose the file (or paste its contents into the big box).
4. Click **Preview**, then **Import selected**.
5. Under **Enable imported items**, Cuebot leaves **ChatLink - Ingest** unticked because it runs
   code. That's normal: Cuebot does this for every action that runs code. You can read the code on
   the Actions page, or [on GitHub](https://github.com/TechDaddyKB/chatlink/blob/main/cuebot/ingest.cs).
   Tick **ChatLink - Ingest**, **ChatLink - Connected** and **ChatLink - Disconnected**, then click
   **Switch on ticked**.

The import also adds a queue named **ChatLink** that runs one message at a time, so stats and
results are always handled in the order they arrive.

### What you imported

**Group "ChatLink"** (runs by itself):

| Action | Started by | Does |
|---|---|---|
| **ChatLink - Ingest** | Custom server: message (ChatLink) | Saves everything ChatLink sends into globals (below). **Refunds** a channel-point redeem when ChatLink refuses it, and marks it **completed** when ChatLink says `done`. |
| **ChatLink - Connected** | Custom server: connection opened | `~mc_connected~` = true |
| **ChatLink - Disconnected** | Custom server: connection closed | `~mc_connected~` and `~mc_in_world~` = false |

**Group "ChatLink Tests"** (39 actions, no triggers; run them by hand from the Actions page to see
each effect): Ping, Request all stats, Get one stat, Capabilities, Pause, Resume, Clear chat mobs,
Revive; channel-point style heal, feed, gifts, buff, pet, mobs of each tier, hotbar shuffle, swap
hands, rename, junk fill, weather, time, creeper hiss, bad potion, lightning, launch, random
teleport, spin, title; bits style high mob, boss, TNT and a burst of 3; broken JSON, line form,
unknown effect; and a "safe tour" of 7 harmless effects in a row.

The test actions send `"refundable":true` without a real redemption, so nothing is refunded on
Twitch when they're refused.

## 3. Check it works

1. Start Minecraft and open a world. The status line says **ChatLink ● live**.
2. In Cuebot, look at the global `~mc_connected~` (true) and `~mc_deaths~`.
3. Run **ChatLink Test - Heal (points)**. You get healed and see `[Chat] ChatLinkTest healed you fully`.

## The globals you get

Everything is kept in Cuebot's **global variables**. The stats, the world details and the last death
message and advancement are kept after Cuebot restarts; the rest (connection, capabilities, last
result and event, answers to `get`) is live only and refills when the game connects.

- **Every stat** as `~mc_<key>~`: `~mc_deaths~`, `~mc_days_since_death~`, `~mc_longest_streak~`,
  `~mc_best_streak_ever~`, `~mc_hostile_kills~`, `~mc_kills_creeper~`, `~mc_last_adv~`,
  `~mc_life_deaths~`… Every key on [Stats and Events](Stats-and-Events) works. Numbers and
  true/false are stored as real numbers and true/false, so counters and "greater than" checks work.
- **Connection and world:** `~mc_connected~`, `~mc_in_world~`, `~mc_world~`, `~mc_hardcore~`,
  `~mc_mod_version~`, `~mc_revive_mode~`.
- **What chat can do now:** `~mc_cap_<field>~` for every [capabilities](Message-Reference#capabilities)
  field: `~mc_cap_paused~`, `~mc_cap_effects~`, `~mc_cap_fx_tnt~`, `~mc_cap_tier_lethal~`…
- **The latest of everything:** `~mc_last_event~` (like `death`), `~mc_last_death_message~`,
  `~mc_last_result~` (like `done spawn for bob: 2× Zombie`), `~mc_last_update~` (time of the last
  stats message), `~mc_last_pong~`.
- **Answers to `get`:** `~mc_stat_<key>~`, like `~mc_stat_deaths~`.

## 4. Turn a channel-point reward into an effect

1. Make the reward **in Cuebot** (**Platforms › Twitch › Rewards › + Reward**, then
   **Save to Twitch**). Twitch only lets an app refund rewards that the same app created; a reward
   made on the Twitch website can start your action but can't be refunded.
2. Don't tick **Skip the request queue** on it: Twitch completes those at once, and they can't be
   refunded any more.
3. Make an action with the trigger **Channel point reward** and pick your reward's title.
4. Add the step **Custom server: send message**: server `ChatLink`, message:

   ```
   {"cmd":"spawn","tier":"medium","viewer":"%user%","source":"points","rewardId":"%rewardId%","redemptionId":"%redemptionId%"}
   ```

`"source":"points"` makes sure it's treated as channel points even if a redemption id ever comes
through empty. That's all. ChatLink answers, and **ChatLink - Ingest** refunds the points if it's refused (game
paused too long, you're dead, tier off…) or marks it completed when it's done.

**With text from the viewer** (for `title` and `rename_item`), tick **User input required** on the
reward and put the text **last**:

```
{"cmd":"title","viewer":"%user%","source":"points","rewardId":"%rewardId%","redemptionId":"%redemptionId%","msg":"%userInput%"}
```

More templates for every effect are on [Redeem Ideas](Redeem-Ideas).

## 5. Bits and Power-ups

**Cheers:** an action with the **Cheer** trigger (set **Minimum bits** and **Maximum bits** to give
different amounts different effects), and the step **Custom server: send message**:

```
{"cmd":"tnt","viewer":"%user%","source":"bits"}
```

**Power-ups** (rewards bought with bits, made on your Twitch dashboard under Viewer Rewards ›
Power-ups): an action with the **Custom power-up redemption** trigger, picking your power-up, and
the same step:

```
{"cmd":"spawn","tier":"high","viewer":"%user%","source":"bits"}
```

`source: bits` tells ChatLink this can't be refunded, so it's [queued](How-ChatLink-Works#what-happens-to-a-bits-command)
and always happens. A Power-up that asks for text has `%userInput%`; put it last as `"msg":"%userInput%"`.

## 6. Chat commands

Make a command (for example `!deaths`) with an action that has the step **Send chat message**:

```
TechDaddy has died ~mc_deaths~ times. Current streak: ~mc_days_since_death~ days (best ~mc_best_streak_ever~).
```

More ideas: `!streak`, `!kills` (`~mc_hostile_kills~`), `!diamonds` (`~mc_diamonds_mined~`),
`!troublemaker` (`~mc_top_troublemaker~`), `!lastdeath` (`~mc_last_death_cause~`),
`!creepers` (`~mc_kills_creeper~`), `!chaos` (`~mc_chat_effects~ effects, ~mc_chat_deaths~ deaths caused by chat`).
[Redeem Ideas](Redeem-Ideas#chat-command-ideas) has more.

## 7. Overlays and alerts

**Overlays:** any overlay text in Cuebot that takes globals can show them: a death counter
(`~mc_deaths~`), a streak counter, a "chat mobs killed" counter.

**Alerts on events:** inside **ChatLink - Ingest**, after the C# step, these are available to more
steps in the same run:

- `%mcType%`: the message type (`stats`, `event`, `result`…)
- `%mcEvent%`: the event name (`death`, `revive`, `boss_kill`, `advancement`, `record`, `new_day`…)
- `%mc_<field>%`: any field of that message, like `%mc_cause%` or `%mc_viewer%` on a death

So add an **If** step (`%mcEvent%` equals `death`) to the end of **ChatLink - Ingest** and put your
alert, sound or chat message inside it:

```
RIP! %mc_cause%. That was death number %mc_deaths% after %mc_streak_lost% days.
```

## Other things Cuebot can do with ChatLink

- **Pause chat from a Stream Deck or hotkey:** an action with the step **Custom server: send
  message** and the message `{"cmd":"pause"}` (and one with `{"cmd":"resume"}`).
- **Show what's on:** use `~mc_cap_paused~` to hide your reward buttons while chat is paused (for
  example with **Reward: set paused**).
- **Ask for numbers on demand:** send `{"cmd":"get","key":"diamonds_mined"}`; the answer appears as
  `~mc_stat_diamonds_mined~`.

## Updating the actions

When a new ChatLink version changes the Cuebot actions, import the new
`chatlink-actions.cuebot` the same way. Cuebot shows what it would change before anything happens,
and makes a backup first.
