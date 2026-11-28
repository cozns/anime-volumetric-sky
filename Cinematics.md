---
title: "Cinematics"
nav_order: 6
---

# Sequencer and Movie Render Queue

Anime Volumetric Sky works with Sequencer (cutscenes, trailers) and Movie Render Queue. You key the sky's values on a
track; the sky and its sun follow while you scrub in the editor, while the level plays, and in Movie Render
Queue renders.

## 1. Values you can key

Drag `BP_AVS_SkyRig` (or `BP_AVS_Sky`) from the Outliner into a Level Sequence, and use **+ Track** on its row.

| `BP_AVS_SkyRig` | What it moves |
|---|---|
| Time Of Day | The time (0 to 24) |
| Manual Cloud Coverage | The cloud amount (used while **Auto Weather** is off) |
| Wind Direction Deg, Wind Speed | The way and speed the clouds flow |
| Moon Phase | How full the moon is |
| Match Exposure Compensation | The sky's brightness for a manual exposure (Quick Start, section 5) |
| Sun Disk Strength, Moon Disk Strength | How many times the screen white the sun and moon disks are drawn |
| Fog Base Density, Weather Fog Scale | The fog (Quick Start, section 3, "More fog") |

| `BP_AVS_Sky` (the parts) | What it moves |
|---|---|
| Time Of Day, Cloud Coverage, Wind Direction Deg, Wind Speed, Moon Phase, Match Exposure Compensation, Sun Disk Strength, Moon Disk Strength, Fog Base Density, Weather Fog Scale | As above |
| Flow Seconds | The cloud flow and the star twinkle (seconds) |
| Weather Blend | 0 is Weather, 1 is Weather Next |

The weather itself (a data asset) is not a track. Set **Manual Weather** on the rig before you play or render, and key
**Manual Cloud Coverage** for more or fewer clouds.

## 2. A time-lapse

1. Select the rig. In **Sky Rig > Time**, turn **Clock Running** off (otherwise the rig's clock also moves the time).
   In **Sky Rig > Weather**, turn **Auto Weather** off and pick **Manual Weather**.
2. Create a Level Sequence, open it, and drag the rig from the Outliner into the Sequencer track list.
3. On the rig's row, **+ Track > Time Of Day**. Key 6 at the first frame and 18 at the last.
4. Scrub: the sky and the sun follow in the viewport.

To let the time run by itself instead, leave **Clock Running** on and key nothing: the rig's clock moves the time while
the sequence plays or renders.

## 3. Rendering with Movie Render Queue

Enable the **Movie Render Queue** plugin in your project (the sky does not need it; your project does).
Open the **Movie Render Queue** window, **Add** your sequence, and **Render (Local)**.

- The sky renders the same as when you play (checked against standalone pictures at the same hour: within 1/255).
- Temporal samples (the Anti-aliasing setting, for example 8 with anti-aliasing off) do not break the sky and the clouds (checked at noon).
- The time, the cloud flow and the lightning follow the values you give the sky, not the engine's clock, so a render
  shows the same sky as the same values in play.

## 4. Tested with

Unreal Engine 5.8, Movie Render Queue rendering in the editor (Render (Local)), PNG output, 1280x720, with tracks on
`BP_AVS_SkyRig`. Not tested: the Path Tracer, Render (Remote) and other executors, tracks on `BP_AVS_Sky`.
