---
title: "Performance & Quality"
nav_order: 8
---

# Performance & Quality

## Cloud Quality

The clouds are marched through in steps, per pixel, at the screen's resolution. **Cloud Quality** sets how many steps.
It is on the rig (**Sky Rig > Look > Cloud Quality**) and on `BP_AVS_Sky` (**Sky > Look**), and your game can set it with
**Set Cloud Quality**.

| Cloud Quality | Cloud edges |
|---|---|
| 2 high (default) | the finest |
| 1 medium | a little coarser |
| 0 low | fine dots along the cloud edges, like a screen tone (some like this look) |

The colours, the shapes of the clouds and how much of the sky they cover are the same at every level: only the edges
change. The quality may differ per player in a multiplayer game; the sky stays the same.

## What it costs

GPU time of the clouds: the frame with the clouds minus the same frame with no clouds, in milliseconds. Median of 6
rounds (the weather rows: 4 rounds).

Measured on: NVIDIA GeForce RTX 4060 Ti, 1920 x 1080, screen percentage 100, Unreal Engine 5.8, the default rendering
settings of a new project. The scene: our test level with the sky only, noon, the default colour set, the camera
looking 35 degrees up with a 70 degree vertical field of view, the clouds flowing. Measured on 29 November 2026.

| Cloud Quality | Coverage 0.25 | Coverage 0.5 | Coverage 1.0 |
|---|---|---|---|
| 2 high (default) | 1.02 ms | 1.20 ms | 0.93 ms |
| 1 medium | 0.72 ms | 0.91 ms | 0.75 ms |
| 0 low | 0.61 ms | 0.75 ms | 0.71 ms |

| Weather (coverage 0.5) | High | Medium | Low |
|---|---|---|---|
| Storm | 0.92 ms | 0.80 ms | 0.75 ms |
| Changing from clear to storm (near the end of the change) | 1.00 ms | 0.92 ms | 0.78 ms |

| Other parts | Cost |
|---|---|
| Rain (full amount, roof map on, the camera moving each frame) | 0.45 ms of GPU |
| Snow (the same) | 0.32 ms of GPU |
| The clock moving the sky (game thread, one frame, `-game`) | 0.22 ms clear, 0.24 ms storm |

**Your scene will differ.** The numbers depend on your GPU, your resolution, how much of the screen is sky, the weather
and the rest of your scene. Measure in your own level (for example with the console command `stat gpu`).

## How to make it lighter

| What | Effect |
|---|---|
| **Cloud Quality** 1 or 0 | fewer steps through the clouds (the table above) |
| A lower screen percentage, or a lower resolution | the clouds are drawn per pixel, so fewer pixels cost less |
| Less sky on the screen | where buildings or ground cover the sky, the clouds are not drawn |
| A smaller or slower roof map | `BP_AVS_Precipitation`: **Shelter Resolution** (default 256) and **Shelter Update Seconds** (default 0.5) |

With coverage 0 the clouds are not marched at all; only the sky colour, the sun, the moon and the stars are drawn.

## The first time you open a level

The first time a level with the sky opens (and the first time a storm shows), the editor compiles the sky's shaders.
That can take a while on the first run of a project; the sky shows when it is done, and later runs use the cache.
