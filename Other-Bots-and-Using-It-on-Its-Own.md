# Other Bots and Using It on Its Own

**In short:** anything that can run a WebSocket server can drive ChatLink: a small script, Node-RED,
a home-made dashboard or another bot. And without any bot, ChatLink still tracks your stats and lets
you trigger effects yourself.

---

## Using it with no bot at all

ChatLink works fine on its own; it just can't hear chat. Without a bot:

- **Stats are still tracked and saved**: streaks, kills, the chat scoreboard, lifetime totals.
  `/chatlink stats` shows the headline numbers in game. They're sent the moment a bot connects later.
- **`/chatlink test <effect>`** runs any effect on yourself: a "random challenge" button for
  your own runs (`/chatlink test random_tp radius=200`, `/chatlink test spawn tier=high`).
- The status line says `○ offline, retry …`. To stop ChatLink trying to connect, switch
  **Connect to the bot** off in [Settings](Settings#connection); the status line then says `○ off`.
  Or switch the status line off.

## What any bot needs to do

1. Run a WebSocket server (ChatLink connects to `ws://127.0.0.1:9000/` by default).
2. When a message arrives, read its `type` and keep what you need (stats, events, results).
3. To make something happen, send a command like `{"cmd":"heal","viewer":"bob"}`.
4. For channel points, include `rewardId` and `redemptionId`, and refund the redeem when the
   `result` says `refused`.

The [Message Reference](Message-Reference) is the complete description.

## A tiny Node.js bot

```js
// Save as bot.mjs, then: npm install ws && node bot.mjs
import { WebSocketServer } from "ws";

const wss = new WebSocketServer({ host: "127.0.0.1", port: 9000 });
console.log("Waiting for Minecraft on ws://127.0.0.1:9000/");

wss.on("connection", (game) => {
  console.log("Minecraft connected");
  game.on("message", (raw) => {
    const msg = JSON.parse(raw);
    if (msg.type === "stats" && msg.scope === "full") console.log("deaths:", msg.deaths, "streak:", msg.days_since_death);
    if (msg.type === "event") console.log("event:", msg.event, msg.cause ?? "");
    if (msg.type === "result") console.log("result:", msg.status, msg.effect, msg.reason || msg.detail);
  });
  // Say hi with a gift.
  game.send(JSON.stringify({ cmd: "give", tier: "useful", viewer: "my-script" }));
});
```

## A tiny Python bot

```python
# pip install websockets   then: python bot.py
import asyncio, json, websockets

async def handle(game):
    print("Minecraft connected")
    await game.send(json.dumps({"cmd": "heal", "viewer": "my-script"}))
    async for raw in game:
        msg = json.loads(raw)
        if msg["type"] == "event":
            print("event:", msg["event"])
        elif msg["type"] == "result":
            print("result:", msg["status"], msg["effect"], msg.get("reason") or msg.get("detail"))

async def main():
    async with websockets.serve(handle, "127.0.0.1", 9000):
        print("Waiting for Minecraft on ws://127.0.0.1:9000/")
        await asyncio.Future()

asyncio.run(main())
```

## The test bot that comes with ChatLink

ChatLink's source has a stand-in bot, `tools/mock_cuebot.py`, that needs nothing but Python. It
prints everything the game sends (one short line per message) and sends whatever you type:

```bash
python3 tools/mock_cuebot.py
```

Then type commands like `{"cmd":"spawn","tier":"low","count":2,"viewer":"me"}` or
`heal viewer=me` and press Enter. Useful for testing and for learning the messages. Get it from
the [repository](https://github.com/TechDaddyKB/chatlink/blob/main/tools/mock_cuebot.py).

## Node-RED

Use a **websocket in** node set to "Listen on" path `/` (Node-RED's own port, usually 1880), and a
**websocket out** node on the same path to reply. Point ChatLink's **Bot address** at
`ws://127.0.0.1:1880/`. Messages arrive as text; add a **json** node to turn them into objects.

## Other stream tools

Many stream tools can run a WebSocket server or have plugins that do. Search your tool's docs for
"WebSocket server". If it can only *connect* to servers (be a client), it can't talk to ChatLink
directly; put a small script (like the ones above) in between.

## Bot on another computer

If your bot runs on a second PC:

1. Make the bot's server listen on its network address (not just `127.0.0.1`). In Cuebot that's
   the **Allow LAN connections** option on **Apps › Servers**.
2. Set ChatLink's **Bot address** to that PC's address, like `ws://192.168.1.20:9000/`.
3. Allow the port through that PC's firewall.

ChatLink has no password, so only do this on a home network you trust.

## Ideas for your own tools

- A **web page** that shows a live death counter and "last killed by".
- A **Discord bot** that posts every death message and new record to a channel.
- A **spreadsheet** of every run: log the `death` events with day, cause and streak.
- A **"chat vote"** script: let chat vote between two effects for 30 seconds and send the winner.
- A **sponsor button**: a physical button (Stream Deck, microcontroller) that sends `random_tp`.

More on [Redeem Ideas](Redeem-Ideas).
