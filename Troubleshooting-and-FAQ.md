# Troubleshooting and FAQ

**In short:** start with `/chatlink` in game (it shows the connection, the queue and what's waiting,
and why), then find your problem below.

---

## The status line says `○ offline, retry …`

ChatLink can't reach your bot.

1. **Is the bot's WebSocket server running?** Cuebot: Apps › Servers › Custom WebSocket servers.
   Streamer.bot: Servers/Clients › WebSocket Servers. Start it.
2. **Same address and port?** ChatLink calls `ws://127.0.0.1:9000/` unless you changed
   [Bot address](Settings#connection). The bot's server must use the same port.
3. **Something else on that port?** Only one program can use a port. Pick another (say 9100) in
   both the bot and ChatLink.
4. **Bot on another computer?** See
   [Other Bots › Bot on another computer](Other-Bots-and-Using-It-on-Its-Own#bot-on-another-computer).
5. After fixing it, wait for the countdown or type `/chatlink reconnect`.

The game log (`logs/latest.log` in your game folder) has a line like
`ChatLink: could not reach Cuebot at ws://127.0.0.1:9000/ (Connection refused); retrying in 30 s`.

## The status line says `○ off`

**Connect to the bot** is switched off in [Settings](Settings#connection).

## I don't see the status line at all

- It only shows **in a world**, not on the title screen.
- F1 hides it with the rest of the HUD.
- **Status line** may be switched off in [Settings › Feedback and HUD](Settings#feedback-and-hud),
  or moved to another corner or off-screen with big offsets.
- Is ChatLink loaded at all? Check your launcher's mod list (or the Mods screen). If not, see
  below.

## ChatLink isn't loading / the game won't start

- **Wrong jar.** The jar must match your **loader** and **Minecraft version**; see the table on
  [Getting Started](Getting-Started#2-pick-the-right-jar). A Fabric jar won't load on Forge, and a
  1.21.4 jar won't load on 1.21.5.
- **Fabric or Quilt without Fabric API.** Install Fabric API for your Minecraft version.
- **Two ChatLink jars** in the mods folder. Keep one.
- **Old loader.** Update your loader to a recent build for your Minecraft version.
- The launcher or crash screen usually names the missing piece ("requires fabric-api", "Minecraft
  version 1.21.4 required").

## Chat redeemed something and nothing happened

1. Type `/chatlink`. It lists channel-point effects that are **waiting** and why
   (`grace_join, 23s left`).
2. Look at your bot's last result (Cuebot: `~mc_last_result~`; Streamer.bot: the global from the
   receiving action). The **reason** says why: see [Message Reference › Every reason](Message-Reference#every-reason).
3. Common ones:
   - `paused`: you pressed F8. Press it again.
   - `tier_disabled`: that danger tier or mob tier is off.
   - `disabled`: that effect is switched off on the Effects settings page.
   - `timeout_in_menu`: you had your inventory open for 60 seconds. Turn off
     **Wait while a menu is open** if you'd rather effects happen anyway.
   - `timeout_grace_join`, `timeout_cooldown`, `timeout_low_health`: the
     [safety rails](How-ChatLink-Works#the-safety-rails) held it for too long. Shorten them or raise
     **Points: wait up to**.
   - `unknown_effect`: the `cmd` in your bot's template has a typo.
   - `no_world`: you weren't in a world.
4. Nothing at all in the bot? The bot never sent the command: check its action and trigger.

## Bits effects aren't happening

Type `/chatlink queue`. Each queued effect shows why it's held, for example
`tnt from amy (held: tier_disabled)`: TNT is Lethal, which is off. Switch the tier on, or use
`/chatlink queue fire` to run whatever can run now, or `/chatlink queue clear` to throw them away.
Queued effects also wait while you're in a menu, dead or paused.

## Refunds don't happen

- The reward must be **created by your bot** (in Cuebot or Streamer.bot), not on the Twitch
  website. Twitch only lets an app refund its own rewards.
- The reward must **not skip the request queue**; those are completed at once and can't be
  refunded.
- The command must carry `rewardId` and `redemptionId` (and be refundable). Check your template.
  Add `"source":"points"` so a redeem with a missing redemption id isn't mistaken for bits.
- **Cuebot users who imported the ChatLink actions before December 2026:** that ChatLink - Ingest
  compared `refundable` against lowercase `true`, but Cuebot reads it as `True`, so it never
  refunded. Import the current [`chatlink-actions.cuebot`](https://github.com/TechDaddyKB/chatlink/raw/main/cuebot/chatlink-actions.cuebot)
  again (or change both `str("refundable") == "true"` checks in the action's code to
  `str("refundable").ToLowerInvariant() == "true"`).

## "Incorrect argument for command"

Check the spelling against [Commands and Keys](Commands-and-Keys). For example, the bits queue
commands are `/chatlink queue`, `/chatlink queue fire` and `/chatlink queue clear`.

## Spawned mobs keep refusing with `mob_not_allowed` or `unknown_mob`

`mob=` must name a mob that's on one of your [mob lists](Settings#mobs) (`mob_not_allowed`
otherwise), using Minecraft's id (`wither_skeleton`, not "Wither Skeleton"). `unknown_mob` means no
mob has that id in your Minecraft version (for example `breeze` before 1.20.3). `spawn_failed` can
mean the mob exists but is switched off in your world (the breeze on 1.20.3–1.20.6 without the
"Update 1.21" experiment); see [Minecraft Versions](Minecraft-Versions).

## The mouse stays inverted / sensitivity stays low

ChatLink restores your settings when the trick ends and when the game closes normally. If the game
crashed during the trick, fix it in **Options › Controls › Mouse Settings**.

---

## FAQ

**Does it work on multiplayer servers?**
Not yet. ChatLink works in single-player worlds (including LAN-opened ones, for the host). On a
server it does nothing.

**Does it work in survival, not just hardcore?**
Yes. Everything works in survival. Revive modes only matter in hardcore, and survival worlds stay
out of your lifetime stats unless you switch **Count non-hardcore worlds** on.

**Does it need cheats / "Allow commands"?**
No. `/chatlink` works without cheats, and effects don't need them either.

**Can it ruin my world?**
Only as much as you allow. Lethal is off by default, as is the Boss tier. TNT and lightning can
break blocks, so think before switching Lethal on. F8 stops everything instantly; F9 removes chat's
mobs.

**Is my base location shown?**
Your `x/y/z` are sent to your bot (not to Twitch) with **Send coordinates** on, which is the default.
They only appear on stream if your bot puts them there. Switch it off to be safe.

**Can viewers type anything into my game?**
Only through effects you made a reward for (`title`, `rename_item`). Their text is cleaned
(no colour codes, no control characters) and cut to 60 / 40 characters. Use your bot's moderation
or a manual reward review for anything sensitive.

**Will it slow my game down?**
ChatLink does a little work once per second and builds the stats every 5 seconds. You won't notice
it.

**Does it work with Sodium, Iris, OptiFine-likes, Distant Horizons…?**
ChatLink doesn't touch rendering except a small text line, so it gets along with performance and
shader mods. It has been tested alongside Sodium and Distant Horizons. If you find a conflict,
please [report it](https://github.com/TechDaddyKB/chatlink/issues).

**Does it send anything to the internet?**
No. ChatLink only talks to the address in **Bot address** (by default, this computer). It has no
telemetry.

**I use a launcher other than X. Does it matter?**
No. ChatLink only cares about your Minecraft version and loader.

**Where do I report a bug?**
[GitHub issues](https://github.com/TechDaddyKB/chatlink/issues). Include your Minecraft version,
loader, ChatLink version, and `logs/latest.log`.
