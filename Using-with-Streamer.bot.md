# Using with Streamer.bot

**In short:** add a custom WebSocket server on port 9000, paste one C# action that stores
ChatLink's stats in globals and refunds refused redeems, and send commands from your reward and
cheer actions with `CPH.WebsocketCustomServerBroadcast`.

[Streamer.bot](https://streamer.bot) is a free stream bot for Windows. Its custom WebSocket servers
are exactly what ChatLink needs. The names and methods on this page were checked against
[Streamer.bot's documentation](https://docs.streamer.bot); menu labels can differ slightly between
Streamer.bot versions.

---

## 1. Add the server

1. Open the **Servers/Clients** tab, then **WebSocket Servers**.
2. Add a new server: address `127.0.0.1`, port `9000`, endpoint `/`. Turn on auto start and start
   it.
3. Note its **position** in the list: the first server is `0`, the second `1`, and so on. The code
   below uses `0`; change it if yours is another number.

## 2. The receiving action (stats into globals, refunds)

Make an action called **ChatLink - Receive** with the trigger
**Core › WebSocket › Custom Server › Message**, choose your server, and add the sub-action
**Core › C# › Execute C# Code** with this code:

```csharp
using System;
using Newtonsoft.Json.Linq;

public class CPHInline
{
    public bool Execute()
    {
        if (!CPH.TryGetArg("data", out string data)) return false;
        JObject msg;
        try { msg = JObject.Parse(data); } catch { return false; }
        string type = (string)msg["type"];

        // Remember which connection the game is, to talk back to it.
        if (CPH.TryGetArg("sessionId", out string sessionId))
            CPH.SetGlobalVar("mc_session", sessionId, false);

        if (type == "stats")
        {
            // Every stat becomes a persisted global: ~mc_deaths~, ~mc_days_since_death~ ...
            foreach (var p in msg.Properties())
                if (p.Name != "type" && p.Name != "v" && p.Name != "scope" && p.Name != "reason")
                    CPH.SetGlobalVar("mc_" + p.Name, p.Value.ToObject<object>(), true);
        }
        else if (type == "hello")
        {
            CPH.SetGlobalVar("mc_connected", true, true);
            CPH.SetGlobalVar("mc_world", (string)msg["world"], true);
            CPH.SetGlobalVar("mc_mod_version", (string)msg["mod_version"], true);
        }
        else if (type == "event")
        {
            string ev = (string)msg["event"];
            CPH.SetGlobalVar("mc_last_event", ev, true);
            if (ev == "death") CPH.SetGlobalVar("mc_last_death_message", (string)msg["cause"], true);
            // Later sub-actions in this action can use %mcEvent% and %mc_<field>%.
            CPH.SetArgument("mcEvent", ev);
            foreach (var p in msg.Properties()) CPH.SetArgument("mc_" + p.Name, p.Value.ToObject<object>());
        }
        else if (type == "result")
        {
            string status = (string)msg["status"];
            bool refundable = (bool?)msg["refundable"] ?? false;
            string rewardId = (string)msg["rewardId"];
            string redemptionId = (string)msg["redemptionId"];
            CPH.SetGlobalVar("mc_last_result", status + " " + (string)msg["effect"] + " for " + (string)msg["viewer"]
                + " " + (string)msg["reason"] + " " + (string)msg["detail"], true);
            if (refundable && !string.IsNullOrEmpty(rewardId) && !string.IsNullOrEmpty(redemptionId))
            {
                if (status == "refused") CPH.TwitchRedemptionCancel(rewardId, redemptionId);   // gives the points back
                else if (status == "done") CPH.TwitchRedemptionFulfill(rewardId, redemptionId); // marks it completed
            }
        }
        else if (type == "stat")
        {
            CPH.SetGlobalVar("mc_stat_" + (string)msg["key"], msg["value"]?.ToObject<object>(), true);
        }
        return true;
    }
}
```

Now `~mc_deaths~`, `~mc_days_since_death~`, `~mc_kills_zombie~` and every other key on
[Stats and Events](Stats-and-Events) work in any Streamer.bot text field. (The `~name~` form only
works for **persisted** globals, which is why the code stores them persisted.)

Optional: an action with **Core › WebSocket › Custom Server › Connection Closed** that sets
`mc_connected` to false.

## 3. Send a command from a channel-point reward

1. Make the reward **in Streamer.bot** (**Platforms › Twitch › Channel Point Rewards**). Twitch only
   lets an app refund rewards the same app created.
2. Don't make it skip the reward request queue: Twitch completes those at once, so they can't be
   refunded.
3. Make an action with the trigger **Twitch › Channel Reward › Reward Redemption**, choose the
   reward, and add **Execute C# Code**:

```csharp
using System;
using Newtonsoft.Json.Linq;

public class CPHInline
{
    public bool Execute()
    {
        CPH.TryGetArg("user", out string user);
        CPH.TryGetArg("rewardId", out string rewardId);
        CPH.TryGetArg("redemptionId", out string redemptionId);
        CPH.TryGetArg("rawInput", out string text);   // what the viewer typed, if the reward asks

        var cmd = new JObject
        {
            ["cmd"] = "spawn",          // the effect
            ["tier"] = "medium",        // its options
            ["viewer"] = user,
            ["rewardId"] = rewardId,
            ["redemptionId"] = redemptionId,
            ["refundable"] = true,
            ["msg"] = text ?? ""
        };
        string session = CPH.GetGlobalVar<string>("mc_session", false);
        CPH.WebsocketCustomServerBroadcast(cmd.ToString(Newtonsoft.Json.Formatting.None), session, 0); // 0 = first server
        return true;
    }
}
```

Change `"cmd"` and the options for each reward (see [Redeem Ideas](Redeem-Ideas)). Building the
JSON in C# like this escapes quotes in names and messages properly.

ChatLink answers; your **ChatLink - Receive** action refunds the points if it's refused and
completes the redeem when it's done.

## 4. Bits

An action with the trigger **Twitch › Chat › Cheer** (its **Range** setting picks how many bits),
and **Execute C# Code**:

```csharp
using System;
using Newtonsoft.Json.Linq;

public class CPHInline
{
    public bool Execute()
    {
        CPH.TryGetArg("user", out string user);
        CPH.TryGetArg("bits", out int bits);
        var cmd = new JObject { ["cmd"] = "tnt", ["viewer"] = user, ["source"] = "bits" };
        // Bigger cheers, bigger effects:
        if (bits >= 1000) { cmd["cmd"] = "spawn"; cmd["tier"] = "high"; cmd["count"] = 3; }
        string session = CPH.GetGlobalVar<string>("mc_session", false);
        CPH.WebsocketCustomServerBroadcast(cmd.ToString(Newtonsoft.Json.Formatting.None), session, 0);
        return true;
    }
}
```

`"source":"bits"` tells ChatLink this can't be refunded, so it's queued and always happens.
Remember TNT is **Lethal** and off by default; a TNT cheer waits in the queue until you turn Lethal
on. Pick something that's on, or turn it on.

The same code works for any trigger that means money (Power-ups, subs, tips): just send
`"source":"bits"`.

## 5. Chat commands and overlays

Make a command `!deaths` whose action sends a Twitch chat message (the Twitch chat "send message"
sub-action) with this text:

```
I've died ~mc_deaths~ times. Streak: ~mc_days_since_death~ days. Best ever: ~mc_best_streak_ever~.
```

Text sources in OBS that Streamer.bot updates, or any overlay that reads Streamer.bot globals, can
use the same `~mc_...~` names.

## 6. Pause from a hotkey or Stream Deck

An action with **Execute C# Code**:

```csharp
public bool Execute()
{
    string session = CPH.GetGlobalVar<string>("mc_session", false);
    CPH.WebsocketCustomServerBroadcast("{\"cmd\":\"pause\"}", session, 0);
    return true;
}
```

and one with `{\"cmd\":\"resume\"}`.

## Notes

- `mc_session` is saved when the first message arrives after the game connects (the game sends
  `hello` straight away, so this is instant). If you send commands before Minecraft has ever
  connected, they go nowhere.
- Streamer.bot's own **Import** can't read Cuebot's `.cuebot` file; use the code on this page.
