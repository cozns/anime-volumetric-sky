---
title: "Multiplayer"
nav_order: 5
---

# Multiplayer: everyone sees the same sky

The sky does not decide anything by itself: it draws the time of day, the clouds, the weather and the lightning from the
values it is given. So in a multiplayer game every machine sees the same sky when every machine gives its sky the same
values. This page shows which values those are, and an example actor that keeps them the same:
`Examples/BP_AVS_ExampleSkySync`.

The sky, the rig and their parts are not replicated, on purpose: your game owns the time and the weather. The example
is the game's side; place it as it is, or read it and do the same in your own Game State.

## 1. The idea: send the base and the rate, not every frame

Do not send the time of day or the cloud flow every frame. Send what they are made from, once, and when it changes:

- the clock: its **Elapsed Seconds** at a moment of the server's time (Game State **Get Server World Time Seconds**),
  whether it runs, its **Start Hour** and **Day Length Minutes**. Every machine then works out the elapsed seconds now
  (`base + server time now − server time of the base`) and runs its own clock from there, every frame, smoothly.
- the things that never move by themselves: the cloud seed, the wind, the moon phase.
- a weather your game picked: from which weather, to which, the server time the change began and how many seconds it
  takes. Every machine works out how far the change is from the server's time, so a player who joins half way through
  sees the change at the same point.

Everything else follows on every machine from these values:

| What the sky shows | Where it comes from | Send it? |
|---|---|---|
| time of day, sun and moon position, colours | the clock: Start Hour + Elapsed Seconds / Day Length | the clock's base (above) |
| cloud flow (the clouds move, the rain falls) | **Flow Seconds** = the clock's Elapsed Seconds | nothing more |
| cloud layout | **Cloud Seed** and Flow Seconds | the seed |
| cloud movement | **Wind Direction Deg**, **Wind Speed** and Flow Seconds | the wind |
| moon phase | **Moon Phase** | the phase |
| weather of the rig's table (Auto Weather on) | the table and the clock's Elapsed Seconds (same table, same seed: same weather at the same second) | nothing more |
| weather your game picks | **Change Weather** | from, to, start, seconds, cloud coverage |
| lightning, and **On Lightning Struck** | the weather, Cloud Seed and Flow Seconds | nothing: it strikes on every machine at the same Flow Seconds |
| colour set, cloud material, quality | assets and settings of the level | no (quality may differ per player) |
| **Cloud Drift M** (if your game adds up a drift) | your game | yes, the drift (or what it is made from) |

## 2. The example: BP_AVS_ExampleSkySync

1. Place `Examples/BP_AVS_ExampleSkySync` in the level, next to the rig (`BP_AVS_SkyRig`). Leave **Rig** empty to use
   the first rig in the level, or pick yours.
2. Play with two or more players. The server's rig runs as usual (its clock, its weather table); the clients' rigs
   follow it.
3. On the server, move the time with the rig's functions as before (**Set Time Of Day**, **Set Clock Running**,
   **Set Day Length**). The example notices within **Update Seconds** (0.05 s) and sends the new base.
4. On the server, pick the weather through the example (not the rig), so it is sent:

| Function (on `BP_AVS_ExampleSkySync`, server only) | What it does |
|---|---|
| Change Weather (New Weather, Seconds) | every machine moves from the weather now to New Weather over Seconds (0: at once); the rig's Auto Weather goes off |
| Use Table Weather | the weather goes back to the rig's table on every machine |
| Set Cloud Coverage (New Cloud Coverage) | the coverage while your game picks the weather |

Called on a client, these do nothing (the server decides).

What it replicates (category *Sky Sync|Replicated*, all from the server): **Revision** (counts the changes; a client
applies the values when it changes, **On Rep Revision**), **Base Server Seconds**, **Base Elapsed**, **Clock Running**,
**Start Hour**, **Day Length Minutes**, **Cloud Seed**, **Wind Direction Deg**, **Wind Speed**, **Moon Phase**,
**Game Weather**, **Weather From**, **Weather To**, **Change Start Server Seconds**, **Change Seconds**,
**Game Cloud Coverage**. The actor is set to **Replicates** and **Always Relevant**; nothing in the project settings is
needed.

How to read its graph (open it and read the comments):

| Function | What it does |
|---|---|
| Step | every Update Seconds (a timer, no tick): on the server, Publish when something changed; on every machine, Apply State |
| Has Changed, Publish | server: the rig's clock and the sky's seed, wind and moon are not what was sent → send them again |
| Apply State | client: the clock's start, length and running from the server, its Elapsed Seconds put to the server's when they are more than **Resync Seconds** (0.05 s) apart; every machine: the game's weather blended by the server's time |
| Server Now | the server's world time (Get Server World Time Seconds) |
| Target Elapsed | the clock's Elapsed Seconds now, from the base |
| Game Blend | how far the game's weather change is, from the server's time |
| Weather Now | the weather asset the sky is closest to now (a new change starts from it) |

## 3. A dedicated server

A dedicated server draws nothing, but keep the rig in the level: its clock is the time the clients follow. Nothing else
is needed; the sky material is simply never drawn there.

## 4. How close it is

Measured with a listen server and two clients on one machine, by our test (one client joins more than
10 seconds late, half way through a weather change):

| At the same moment, by the server's time | Measured |
|---|---|
| Flow Seconds (the clouds', the rain's and the lightning's time) | at most 0.05 s apart (median 0.003 to 0.04 s) |
| Time of day | at most what 0.05 s of the clock moves |
| Weather, its blend, cloud coverage, rain | the same weathers; blend and coverage within 0.0003 |
| Lightning (60 s of storm) | the same 8 flashes on every machine, starting at most 0.023 s apart |
| Pictures of the same view | a mean difference under 1/255 |
| A client that joined 22 s late, half way through a weather change | the same as the others from its first frame with the server's values |

The clients follow the server's time as the engine estimates it on each client (Get Server World Time Seconds). Right
after the server stalls (for example while it compiles shaders the first time it shows a storm), that estimate can be
off by a few tenths of a second for some seconds; the clouds then move a few metres apart. It is the same on any
replicated actor and settles by itself.

## 5. Common mistakes

- **Running each client's clock on its own.** The clocks start at different moments (a late player starts at 0) and
  drift. Send the base and the rate.
- **Making Flow Seconds from the engine's time** (Get Game Time In Seconds, Real Time Seconds, a sum of Delta Seconds).
  It differs on every machine: the clouds, the rain and the lightning will not match. Make it from the server's time.
- **Sending the time of day every frame.** It costs bandwidth and the time jumps with the network. Send the base once.
- **Changing the weather on a client** (the rig's Change Weather on one machine). Only that machine changes.
- **Using the demo's control panel in a client's window.** In the demo lake with the example placed, use the panel in
  the server's window: its time buttons move the server's rig, and the example sends that. Its weather buttons call the
  rig's own Change Weather, which the example does not send (your game calls the example's Change Weather instead).

## 6. Try it in the demo lake

1. Open `Maps/L_AVS_Demo`.
2. Drag `Examples/BP_AVS_ExampleSkySync` into the level (anywhere).
3. Next to the **Play** button, open the menu (**⋮**): **Number of Players** 2, **Net Mode** *Play As Listen Server*.
4. Press **Play**. Two windows open: the server's and a client's. With the panel's view button, pick the same view in both windows: the clouds, the colours
   and the rain are the same, and they stay the same as the day goes on.
5. In the server's window, use the panel's time slider: the client's sky follows within a moment.
