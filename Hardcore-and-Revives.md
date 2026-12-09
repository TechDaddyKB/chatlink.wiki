# Hardcore and Revives

**In short:** in a hardcore world, dying normally ends the world. ChatLink gives you three other
choices: respawn as if it weren't hardcore (**AUTO**), stay a ghost until chat pays to bring you
back (**CHAT**, the default), or get back up on the spot (**IN_PLACE**).

---

## Survival worlds

In a normal (non-hardcore) world nothing changes: you die, you press **Respawn**, you play on.
ChatLink counts the death, tells your bot (`death` event), and gives you the
**Grace after revive/respawn** (30 s) before harmful channel-point effects can hit you again.
The revive mode setting does nothing in survival worlds.

## Hardcore worlds: the three revive modes

Pick one in [Settings › Queue and revive](Settings#queue-and-revive) → **Hardcore revive mode**.
You can change it any time, even mid-stream.

### AUTO: respawn like normal survival

You die, the death screen appears, you click the button, and you respawn in **survival** at your
bed (or world spawn) instead of becoming a spectator. Your items drop where you died, as in
survival.

Your bot gets a `death` event, then a `revive` event with `"mode":"auto"`. You get the
**invulnerable after revive** time (5 s) and the revive grace (30 s).

### CHAT: chat decides (default)

The moment you die, ChatLink tells your bot `awaiting_revive`, sets the stat `awaiting_revive` to
`true`, and shows "You died. Waiting for chat to revive you…". On the death screen, the button
turns you into a **spectator** (a ghost that can fly around but can't touch anything). Now chat can
pay to bring you back.

A **revive** happens when any of these arrives:

- your bot sends `{"cmd":"revive","viewer":"bob"}` (for example from a channel-point reward or a
  big cheer);
- you press the **Revive** key (not set by default; set it in Controls);
- you type `/chatlink revive`.

When revived, you're moved to your bed or respawn anchor (or the world spawn if that's gone),
switched to survival, given **Health after revive** (5 hearts), made invulnerable for 5 seconds,
and given the revive grace. You see "Revived by bob! (chat)" in your chat (with **Chat line** on),
and your bot gets `revive` with `"mode":"chat"` and `"by":"bob"`.

If the revive arrives while you're still on the death screen, ChatLink presses the button for you
and then revives you.

Your items are where you died (like any death), so hurry: dropped items vanish after 5 minutes.

The waiting is saved with the world. If you close the game while you're a ghost, you're still
waiting next time, and the bot gets `awaiting_revive` again when you open the world.

**While you're a ghost**, channel-point effects wait and then refund (`player_dead`), and bits
effects stay in the queue until you're back.

### IN_PLACE: get back up

You never see the death screen. When a hit would kill you, ChatLink cancels the death, puts out
fire, resets your fall, stops you moving, and sets your health to **Health after revive**. If you
fell into the void, you're moved to your respawn point. You keep all your items.

It still counts as a death: the `deaths` stat goes up, the streak resets, the `death` event is
sent (with what killed you), and then a `revive` with `"mode":"in_place"`. You're invulnerable for
5 seconds.

In-place doesn't remove potion effects or move you away from whatever killed you (lava, a mob), so
use the 5 seconds of invulnerability to get out.

A **totem of undying** still works first: if you're holding one in either hand, ChatLink lets
Minecraft use the totem instead.

## Revives and the bot

| You want | Send |
|---|---|
| A revive | `{"cmd":"revive","viewer":"bob"}` |
| Line form | `revive viewer=bob` |

ChatLink answers with a `result`: `done` (with `"detail":"revive"`), or `refused` with
`not_awaiting_revive` (nobody's waiting, for example because you're alive or the mode isn't CHAT)
or `no_player`. Revives happen right away: they aren't queued like bits effects, don't wait like
channel-point effects, and work even while chat is paused (F8). A channel-point "Revive" reward is
refunded at once if nobody needs reviving. A **bits** revive that arrives when nobody needs
reviving is simply refused, and bits can't be refunded, so only offer bits revives while
`~mc_awaiting_revive~` is true (or have your bot reply to the viewer). See [Redeem Ideas](Redeem-Ideas) for ways to sell revives.

## Stats that care about death

- `deaths`, `days_since_death`, `longest_streak`, `revives`, `awaiting_revive`
- `last_death_cause`, `last_death_killer`, `last_death_x/y/z`, `last_death_dim`, `deadliest_mob`
- `chat_deaths` when chat's mobs or TNT got you
- `life_deaths`, `best_streak_ever` across all your hardcore worlds

[Stats and Events](Stats-and-Events) explains each one.

## Differences on some versions

On **Forge for Minecraft 1.20 to 1.20.4**, ChatLink can't change the hardcore respawn screen. In
**AUTO** mode you're switched from spectator to survival one game tick (1/20 of a second) after you
respawn instead. You'll hardly notice. See [Mod Loaders › Forge](Mod-Loaders#forge).
