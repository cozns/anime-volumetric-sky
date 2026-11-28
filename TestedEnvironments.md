---
title: "Tested Environments & Known Limits"
nav_order: 9
---

# Tested Environments & Known Limits

## Tested with

| | |
|---|---|
| Engine | Unreal Engine 5.8 |
| Platform | Windows, DirectX 12 (SM6), desktop |
| GPU | NVIDIA GeForce RTX 4060 Ti |
| Projects | a new Blank project with its default rendering settings (Lumen), and a project with no settings at all |
| Levels | levels made from **Basic** and **Empty Level**, and the product's own levels |
| Play | in the editor, Play In Editor, and standalone (`-game`) |
| Multiplayer | a listen server and two clients on one machine, one client joining late ([Multiplayer](Multiplayer.md), section 4) |
| Cinematics | Sequencer, and Movie Render Queue rendering in the editor (Render (Local)), PNG output, 1280 x 720, with tracks on `BP_AVS_SkyRig` ([Cinematics](Cinematics.md), section 4) |

## Not tested in this version

- Mobile, VR, consoles, Mac and Linux.
- Forward Shading, and projects with Lumen turned off.
- Open World (World Partition) levels.
- Movie Render Queue: the Path Tracer, Render (Remote) and other executors, tracks on `BP_AVS_Sky`.
- A dedicated server with real network delay (the sky is not drawn on a dedicated server; see [Multiplayer](Multiplayer.md), section 3).

## What it does not do

- Clouds do not cast shadows on the ground.
- The camera cannot fly into or through the clouds; you can fly under them.
- It is not made to be used together with the engine's Sky Atmosphere, Volumetric Cloud or `BP_Sky_Sphere` in the same
  level. Remove them (the product does not remove anything by itself; [Quick Start](QuickStart.md), section 2).
- No weather sounds, no wet ground and no snow that piles up.
- Nothing is replicated by itself: your game passes the same values to every machine ([Multiplayer](Multiplayer.md)).

## Known limits

| What you may see | Why |
|---|---|
| Fine dots along the cloud edges at **Cloud Quality** 0 | the low level marches fewer steps; this is the look of that level ([Performance & Quality](Performance.md)) |
| Far mountains fade into the sky | the sky is a sphere of about 10 km around the sky actor (or the rig); raise the actor's Scale to make it larger ([FAQ / Troubleshooting](FAQ.md)) |
| When the rain or snow amount changes, new drops and flakes appear in place | the rain and snow are drawn from the time, the drop number and a seed, not simulated, so every machine shows the same rain |
| When the wind changes, falling rain turns a little at once | the same reason |
| A yellow warning in the editor while lightning flashes | depends on the combination of your lights' **Forward Shading Priority** values |
| Right after the server stalls, clients' clouds can be a few metres apart for some seconds | the clients follow the server's time as the engine estimates it; it settles by itself ([Multiplayer](Multiplayer.md), section 4) |
| A level waits for shader compiling the first time | the sky's shaders compile once per project and are cached ([Performance & Quality](Performance.md)) |
