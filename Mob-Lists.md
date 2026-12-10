# Mob Lists

Ready-to-paste mob lists for ChatLink's five mob settings, with **every mob in Minecraft**
sorted into a tier by how much damage it does. Copy a line, paste it into the matching box in
ChatLink's settings, and you're done.

> **Short version:** paste the five [**Core lists**](#core-lists), then add the
> [**add-ons for your Minecraft version**](#version-add-ons) to the end of each line. Or paste the
> [**Everything lists**](#everything-lists): they work on every version, because ChatLink skips
> mobs your version doesn't have.

## Where to paste them

Open ChatLink's settings (type `/chatlink config` in a world, or see
[Opening the settings](Settings#opening-the-settings)), choose the **Mobs** page, and paste each
line into its box. Changes apply straight away.

| Box in settings | Setting key in `chatlink.json` | What it's for |
|---|---|---|
| **Passive mobs** (list) | `mobsPassive` | [`spawn_passive`](Effects#spawn_passive): friendly animals |
| **Low tier mobs** | `mobsLow` | [`spawn`](Effects#spawn) with `tier=low` |
| **Medium tier mobs** | `mobsMedium` | `spawn` with `tier=medium` |
| **High tier mobs** | `mobsHigh` | `spawn` with `tier=high` |
| **Boss tier mobs** | `mobsBoss` | `spawn` with `tier=boss` (one at a time) |

**How the format works:** names separated by commas, like `zombie, skeleton, spider`. The names
are Minecraft's own mob ids (lower case, underscores instead of spaces), which is why it's
`wither_skeleton` and not "Wither Skeleton". Spaces after the commas don't matter, and
`minecraft:zombie` works too.

**Rules worth knowing** (from [Settings](Settings#mobs)):
- **Put each mob in one list only.** If a mob is in two, the first tier wins (low → medium →
  high → boss), which may not be what you meant.
- A viewer can ask for a specific mob (`mob=creeper`) only if it's on one of your lists and that
  tier is switched on. So your lists also decide **which mobs chat may name**.
- A mob your Minecraft version doesn't have is **skipped** when ChatLink picks a random mob. If a
  viewer names it, it's refused (`unknown_mob`, or `spawn_failed` if it needs an experiment that's
  off), and channel points are refunded.
- The **Boss** tier is off by default. Switch it on under **Mobs** when you're ready for it.
- If you edit `chatlink.json` by hand instead, each list is a JSON list:
  `"mobsLow": ["zombie", "skeleton", "spider"]`.

## How mobs were sorted

Tiers follow the damage each mob does **to you, per hit, on Normal difficulty**, from the
[Minecraft Wiki's mob damage table](https://minecraft.fandom.com/wiki/Mob#Damage_dealt_by_hostile_and_neutral_mobs).
Your health is 20 points (10 hearts), so 2 damage is one heart.

| Tier | Rule | Example |
|---|---|---|
| **Passive** | Never attacks you | cow, horse, villager |
| **Low** | About 3 damage a hit or less (1½ hearts; a skeleton arrow can do 4) | zombie, spider, skeleton |
| **Medium** | 4–7 damage a hit, or a weaker hit with a nasty extra (a long lasting effect, a big throw, a trident) | enderman, witch, husk |
| **High** | 8 or more a hit, explosions, or mobs that summon more mobs | creeper, vindicator, iron golem |
| **Boss** | Minecraft's boss mobs, plus the warden | wither, warden |

On **Easy** most hits are smaller and on **Hard** about 1½× bigger, so the order stays the same.

**Neutral mobs** (wolves, bees, endermen, iron golems…) are in the damage tiers, not the passive
list: with **Hostile mobs target you** switched on (the default), ChatLink makes you the target of
every mob it spawns from these tiers, the same way it does for zombies and skeletons.

**These differ from ChatLink's own defaults**, on purpose, because they follow damage:
- **creeper** is High here (its explosion can do 43); the default puts it in Medium.
- **phantom** is Low here (2 a hit); the default puts it in Medium.
- **breeze** is Medium here (little damage, big knockback); the default puts it in High.
- **fox**, **goat** and **llama** are in the default passive list, but they can hurt you, so
  they're in Low here.

If you prefer the defaults for any of these, just move the name to the other line. It's your
stream: the tiers are a starting point, not a rule.

**Left out on purpose:** the **giant** (`giant`). It exists, but it has no brain: it stands still
and never attacks. Add it to any list if you want a very large, very confused zombie.

## Core lists

These mobs are in **every Minecraft version ChatLink supports (1.20 and newer)**.
Which passive mobs you can tame, and how: [Taming](#taming).

**Passive mobs** (`mobsPassive`):

```
allay, axolotl, bat, camel, cat, chicken, cod, cow, donkey, frog, glow_squid, horse, mooshroom, mule, ocelot, parrot, pig, rabbit, salmon, sheep, skeleton_horse, sniffer, snow_golem, squid, strider, tadpole, tropical_fish, turtle, villager, wandering_trader, zombie_horse
```

**Low tier mobs** (`mobsLow`):

```
bee, cave_spider, dolphin, endermite, fox, goat, llama, panda, phantom, pufferfish, silverfish, skeleton, slime, spider, trader_llama, zombie, zombie_villager
```

**Medium tier mobs** (`mobsMedium`):

```
drowned, enderman, guardian, hoglin, husk, illusioner, magma_cube, piglin, pillager, polar_bear, shulker, stray, witch, wolf, zoglin
```

**High tier mobs** (`mobsHigh`):

```
blaze, creeper, evoker, ghast, iron_golem, piglin_brute, ravager, vex, vindicator, wither_skeleton, zombified_piglin
```

**Boss tier mobs** (`mobsBoss`):

```
elder_guardian, ender_dragon, warden, wither
```

## Version add-ons

Newer Minecraft versions bring more mobs. Add the ones for **your version and every version
before it** to the end of the matching core line, with a comma in front. For example, on 1.21.6
you'd add the lines for 1.20.3, 1.20.5, 1.21.2 and 1.21.6.

Some mobs first arrived behind an **experiment** (a test switch you turn on when creating a
world). On those versions they exist only in worlds with the experiment on; elsewhere ChatLink
skips them.

### 1.20.3 (experiment) / 1.21

| Add to | Add this | Mob |
|---|---|---|
| Medium tier mobs | `, breeze` | Breeze — Little damage, but its knockback can cause big falls. Needs the “Update 1.21” experiment on 1.20.3–1.20.6 |

### 1.20.5

| Add to | Add this | Mob |
|---|---|---|
| Passive mobs | `, armadillo` | Armadillo |
| Low tier mobs | `, bogged` | Bogged — Needs the “Update 1.21” experiment on 1.20.5–1.20.6 |

### 1.21.2 (experiment) / 1.21.4

| Add to | Add this | Mob |
|---|---|---|
| Low tier mobs | `, creaking` | Creaking — Freezes while you look at it. Needs the “Winter Drop” experiment on 1.21.2–1.21.3 |

### 1.21.6

| Add to | Add this | Mob |
|---|---|---|
| Passive mobs | `, happy_ghast` | Happy Ghast |

### 1.21.9

| Add to | Add this | Mob |
|---|---|---|
| Passive mobs | `, copper_golem` | Copper Golem |

### 1.21.11

| Add to | Add this | Mob |
|---|---|---|
| Passive mobs | `, camel_husk` | Camel Husk |
| Low tier mobs | `, nautilus` | Nautilus |
| Low tier mobs | `, zombie_nautilus` | Zombie Nautilus |
| Low tier mobs | `, parched` | Parched |

### 26.2

| Add to | Add this | Mob |
|---|---|---|
| Passive mobs | `, sulfur_cube` | Sulfur Cube |

### 26.4

| Add to | Add this | Mob |
|---|---|---|
| Low tier mobs | `, frostbite` | Frostbite — Also throws ice balls |

## Everything lists

All 90 mobs, sorted the same way. **These work on every version:** ChatLink skips the mobs your
version doesn't have, so you can paste these once and forget about it.

**Passive mobs** (`mobsPassive`):

```
allay, axolotl, bat, camel, cat, chicken, cod, cow, donkey, frog, glow_squid, horse, mooshroom, mule, ocelot, parrot, pig, rabbit, salmon, sheep, skeleton_horse, sniffer, snow_golem, squid, strider, tadpole, tropical_fish, turtle, villager, wandering_trader, zombie_horse, armadillo, happy_ghast, copper_golem, camel_husk, sulfur_cube
```

**Low tier mobs** (`mobsLow`):

```
bee, cave_spider, dolphin, endermite, fox, goat, llama, panda, phantom, pufferfish, silverfish, skeleton, slime, spider, trader_llama, zombie, zombie_villager, bogged, creaking, nautilus, parched, zombie_nautilus, frostbite
```

**Medium tier mobs** (`mobsMedium`):

```
drowned, enderman, guardian, hoglin, husk, illusioner, magma_cube, piglin, pillager, polar_bear, shulker, stray, witch, wolf, zoglin, breeze
```

**High tier mobs** (`mobsHigh`):

```
blaze, creeper, evoker, ghast, iron_golem, piglin_brute, ravager, vex, vindicator, wither_skeleton, zombified_piglin
```

**Boss tier mobs** (`mobsBoss`):

```
elder_guardian, ender_dragon, warden, wither
```

Want gentler chaos? Leave the **High** or **Boss** boxes empty or switch those tiers off, and
viewers can't spawn anything from them.

## Taming

Some passive mobs can become **yours**. This works the same on mobs chat spawns as on wild ones.
How to do it in **Minecraft 26.4**, checked against the game's own code:

### Passive mobs you can tame

| Mob | Id | How to tame it | After that |
|---|---|---|---|
| Cat | `cat` | Hold **raw cod** or **raw salmon**, walk up slowly and feed it. Each fish has a **1 in 3** chance; hearts mean it worked. | Follows you, sits when you right-click it, and scares off creepers and phantoms. |
| Parrot | `parrot` | Feed it **seeds**: wheat, melon, pumpkin, beetroot or torchflower seeds, or a pitcher pod. Each has a **1 in 10** chance. **Never feed a parrot a cookie: it kills it.** | Rides on your shoulder and copies nearby mob sounds. |
| Horse | `horse` | With an **empty hand**, ride it again and again until hearts appear instead of it throwing you off. Feeding it sugar, wheat, apples, golden carrots or golden apples first makes it calmer. | Needs a **saddle** to steer. Can wear horse armour. |
| Donkey, Mule | `donkey`, `mule` | Same as the horse. | Needs a saddle to steer. Can carry a **chest**. |
| Zombie horse | `zombie_horse` | **From 1.21.11:** same as the horse; **red mushrooms** are its food. **Before 1.21.11** it can't be tamed. | Needs a saddle to steer. |
| Skeleton horse | `skeleton_horse` | **Can't be tamed.** Minecraft ignores you unless it's already tame, and only the ones from a skeleton-trap lightning strike come tame. A chat-spawned one just wanders. | |

### Passive mobs you can ride without taming

| Mob | Id | How |
|---|---|---|
| Camel | `camel` | Already counts as tame: put a **saddle** on it and ride. Two players fit. Cactus feeds and breeds it. |
| Camel husk | `camel_husk` | **From 1.21.11.** Like the camel: saddle it and ride. A rabbit's foot feeds and breeds it. |
| Happy ghast | `happy_ghast` | **From 1.21.6.** Not tamed: put a **harness** on a grown-up one and ride it through the sky (up to four players). Snowballs feed it. |

### Passive mobs that trust you instead

These never become pets, but they stop running away or start helping.

| Mob | Id | How |
|---|---|---|
| Allay | `allay` | Give it **any item**. It collects more of that item and brings them to you (or to a note block that just played). Take the item back to undo it. |
| Ocelot | `ocelot` | Feed it **raw cod** or **raw salmon** until hearts appear. It stops running from you. (It never becomes a cat.) |
| Axolotl | `axolotl` | Can't be tamed. Hold a **bucket of tropical fish** and it follows you; scoop it up in a **water bucket** to keep it. It helps you fight underwater mobs. |

Every other mob in the passive list can't be tamed.

### Tameable mobs in the other lists

These can be tamed too, but they hurt you, so they're in the damage tiers:

| Mob | Id | List | How |
|---|---|---|---|
| Wolf | `wolf` | Medium | Feed it **bones**, **1 in 3** chance each. A wolf from this list is sent **at** you, so you'd be taming it mid-fight. For a friendly wolf, use the [`pet`](Effects#pet) effect instead. |
| Llama, Trader llama | `llama`, `trader_llama` | Low | Ride it again and again until hearts appear; wheat or hay bales help. It can carry a chest and wear a carpet. |
| Nautilus, Zombie nautilus | `nautilus`, `zombie_nautilus` | Low | **From 1.21.11.** Feed it a **pufferfish** (or a bucket of pufferfish), **1 in 3** chance each. |
| Fox | `fox` | Low | Never tamed. Breed two foxes with sweet berries or glow berries: the baby **trusts** you and defends you. |

### Tamed chat mobs and ChatLink

- **ChatLink's [`pet`](Effects#pet) effect** gives you an already-tamed **wolf, cat or parrot** named
  after the viewer. Those are yours from the start, and **Remove chat mobs** (F9) never touches
  them.
- **A mob chat spawned becomes yours when you tame it** (from **ChatLink 0.3.3**). It stops
  counting toward **Most live chat mobs**, and **F9**, `/chatlink clearmobs` and a bot's
  `clear_mobs` command leave it alone. It keeps the viewer's name. This goes for anything with an
  owner: horses, donkeys, mules, llamas, cats, parrots, wolves and nautiluses. Mobs you ride without
  taming (camels, happy ghasts) and mobs that only trust you (allays, ocelots, axolotls) still
  count as chat's.
- **On ChatLink 0.3.2 and older**, a tamed chat mob is still removed by **F9**. To keep one, take
  ChatLink's mark off it while you stand next to it (needs cheats on, for example through
  **Open to LAN**):
  ```
  /tag @e[type=minecraft:horse,limit=1,sort=nearest] remove chatlink.mob
  ```
  Change `horse` to the mob you tamed.

## The full table

Damage is per hit on **Normal** difficulty, in health points (2 = one heart).

| Mob | Id | Tier | Since | Damage | Good to know |
|---|---|---|---|---|---|
| Allay | `allay` | Passive | 1.20 | none |  |
| Armadillo | `armadillo` | Passive | 1.20.5 | none |  |
| Axolotl | `axolotl` | Passive | 1.20 | none | Dries out on land |
| Bat | `bat` | Passive | 1.20 | none |  |
| Camel | `camel` | Passive | 1.20 | none |  |
| Camel Husk | `camel_husk` | Passive | 1.21.11 | none |  |
| Cat | `cat` | Passive | 1.20 | none |  |
| Chicken | `chicken` | Passive | 1.20 | none |  |
| Cod | `cod` | Passive | 1.20 | none | Fish: flops and dies on land |
| Copper Golem | `copper_golem` | Passive | 1.21.9 | none |  |
| Cow | `cow` | Passive | 1.20 | none |  |
| Donkey | `donkey` | Passive | 1.20 | none |  |
| Frog | `frog` | Passive | 1.20 | none |  |
| Glow Squid | `glow_squid` | Passive | 1.20 | none | Dies on land |
| Happy Ghast | `happy_ghast` | Passive | 1.21.6 | none |  |
| Horse | `horse` | Passive | 1.20 | none |  |
| Mooshroom | `mooshroom` | Passive | 1.20 | none |  |
| Mule | `mule` | Passive | 1.20 | none |  |
| Ocelot | `ocelot` | Passive | 1.20 | none |  |
| Parrot | `parrot` | Passive | 1.20 | none |  |
| Pig | `pig` | Passive | 1.20 | none |  |
| Rabbit | `rabbit` | Passive | 1.20 | none |  |
| Salmon | `salmon` | Passive | 1.20 | none | Fish: flops and dies on land |
| Sheep | `sheep` | Passive | 1.20 | none |  |
| Skeleton Horse | `skeleton_horse` | Passive | 1.20 | none |  |
| Sniffer | `sniffer` | Passive | 1.20 | none |  |
| Snow Golem | `snow_golem` | Passive | 1.20 | none | Throws snowballs at monsters; only knockback |
| Squid | `squid` | Passive | 1.20 | none | Dies on land |
| Strider | `strider` | Passive | 1.20 | none | Shivers and is slow outside lava |
| Sulfur Cube | `sulfur_cube` | Passive | 26.2 | none |  |
| Tadpole | `tadpole` | Passive | 1.20 | none | Dies on land |
| Tropical Fish | `tropical_fish` | Passive | 1.20 | none | Fish: flops and dies on land |
| Turtle | `turtle` | Passive | 1.20 | none |  |
| Villager | `villager` | Passive | 1.20 | none |  |
| Wandering Trader | `wandering_trader` | Passive | 1.20 | none | Despawns after a while |
| Zombie Horse | `zombie_horse` | Passive | 1.20 | none |  |
| Bee | `bee` | Low | 1.20 | 2 + Poison 10 s | Stings once, then dies |
| Bogged | `bogged` | Low | 1.20.5 | 3–4 (arrow) + Poison 5 s | Needs the “Update 1.21” experiment on 1.20.5–1.20.6 |
| Cave Spider | `cave_spider` | Low | 1.20 | 2 + Poison 7 s |  |
| Creaking | `creaking` | Low | 1.21.2 | 3 | Freezes while you look at it. Needs the “Winter Drop” experiment on 1.21.2–1.21.3 |
| Dolphin | `dolphin` | Low | 1.20 | 3 |  |
| Endermite | `endermite` | Low | 1.20 | 2 |  |
| Fox | `fox` | Low | 1.20 | 2 |  |
| Frostbite | `frostbite` | Low | 26.4 | 3 + freezing 3 s | Also throws ice balls |
| Goat | `goat` | Low | 1.20 | 2 (ram) | Knocks you back |
| Llama | `llama` | Low | 1.20 | 1 (spit) |  |
| Nautilus | `nautilus` | Low | 1.21.11 | 3 |  |
| Panda | `panda` | Low | 1.20 | 3 | Aggressive pandas hit for 6 |
| Parched | `parched` | Low | 1.21.11 | 3–4 (arrow) + Weakness 11 s |  |
| Phantom | `phantom` | Low | 1.20 | 2 | Flies |
| Pufferfish | `pufferfish` | Low | 1.20 | 2–3 + Poison | Flops and dies on land |
| Silverfish | `silverfish` | Low | 1.20 | 1 |  |
| Skeleton | `skeleton` | Low | 1.20 | 3–4 (arrow) |  |
| Slime | `slime` | Low | 1.20 | 3 (big: 4) | Splits when killed |
| Spider | `spider` | Low | 1.20 | 2 |  |
| Trader Llama | `trader_llama` | Low | 1.20 | 1 (spit) |  |
| Zombie | `zombie` | Low | 1.20 | 3 |  |
| Zombie Nautilus | `zombie_nautilus` | Low | 1.21.11 | 3 |  |
| Zombie Villager | `zombie_villager` | Low | 1.20 | 3 |  |
| Breeze | `breeze` | Medium | 1.20.3 | 1.5 (wind charge) | Little damage, but its knockback can cause big falls. Needs the “Update 1.21” experiment on 1.20.3–1.20.6 |
| Drowned | `drowned` | Medium | 1.20 | 3 (trident: 8) | Some carry a trident |
| Enderman | `enderman` | Medium | 1.20 | 7 | Teleports |
| Guardian | `guardian` | Medium | 1.20 | 6 (laser) | Flops on land; best near water |
| Hoglin | `hoglin` | Medium | 1.20 | 3–8 | Throws you into the air |
| Husk | `husk` | Medium | 1.20 | 3 + Hunger 30 s |  |
| Illusioner | `illusioner` | Medium | 1.20 | 3–5 (arrow) + Blindness | No spawn egg, but ChatLink can spawn it |
| Magma Cube | `magma_cube` | Medium | 1.20 | 6 (big) | Splits when killed |
| Piglin | `piglin` | Medium | 1.20 | 4 (crossbow) or 8 (sword) |  |
| Pillager | `pillager` | Medium | 1.20 | 4 (crossbow) |  |
| Polar Bear | `polar_bear` | Medium | 1.20 | 6 |  |
| Shulker | `shulker` | Medium | 1.20 | 4 + Levitation 10 s | Doesn't move; the fall after levitating can hurt more |
| Stray | `stray` | Medium | 1.20 | 3–4 (arrow) + Slowness 30 s |  |
| Witch | `witch` | Medium | 1.20 | 6 + Poison, Slowness, Weakness | Drinks healing potions |
| Wolf | `wolf` | Medium | 1.20 | 4 |  |
| Zoglin | `zoglin` | Medium | 1.20 | 3–8 | Throws you into the air |
| Blaze | `blaze` | High | 1.20 | 6 (hit), 9 (fireball) + fire | Flies |
| Creeper | `creeper` | High | 1.20 | up to 43 (explosion) | Breaks blocks |
| Evoker | `evoker` | High | 1.20 | 6 (fangs) + summons vexes (9) |  |
| Ghast | `ghast` | High | 1.20 | up to 12 (explosion) + fire | Flies; breaks blocks |
| Iron Golem | `iron_golem` | High | 1.20 | 7.5–21.5 | Throws you into the air |
| Piglin Brute | `piglin_brute` | High | 1.20 | 13 |  |
| Ravager | `ravager` | High | 1.20 | 12 | The wiki also calls it a boss |
| Vex | `vex` | High | 1.20 | 9 | Flies through walls; disappears after a while |
| Vindicator | `vindicator` | High | 1.20 | 13 |  |
| Wither Skeleton | `wither_skeleton` | High | 1.20 | 8 + Wither 10 s |  |
| Zombified Piglin | `zombified_piglin` | High | 1.20 | 8 | Calls nearby zombified piglins in |
| Elder Guardian | `elder_guardian` | Boss | 1.20 | 8 (laser) + Mining Fatigue III 5 min | Flops on land |
| Ender Dragon | `ender_dragon` | Boss | 1.20 | 10 (hit), breath and fireballs | Breaks blocks; outside the End it flies around far above |
| Warden | `warden` | Boss | 1.20 | 30 (hit), 10 (sonic boom) |  |
| Wither | `wither` | Boss | 1.20 | 8 (skull) + Wither, birth explosion 69 | Breaks blocks |

## Tips

- **Water mobs on land:** fish, squid, tadpoles and axolotls flop around and die after a short
  while; guardians and elder guardians flop too. Fun once, but chat may feel cheated. Leave them
  out if you never play near water.
- **Mobs that break blocks:** the creeper, ghast, wither and ender dragon can wreck your build.
  The ender dragon outside the End mostly flies around high above you.
- **Mobs from other mods** work too: use their full id, like `othermod:dragon`, and put them in
  whichever tier feels right.
- After pasting, try `/chatlink test spawn tier=low` (and the other tiers) to see what comes out.
- Lists are checked when a spawn happens, so a typo doesn't break anything: a misspelled mob is
  skipped in random picks and refused if a viewer names it.

---
Tiers by damage from the [Minecraft Wiki](https://minecraft.fandom.com/wiki/Mob) (Normal
difficulty). Mob ids and the version each mob arrived in are checked against Minecraft's own game
files for every version from 1.20 to 26.4.
