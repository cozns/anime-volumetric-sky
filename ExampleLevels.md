---
title: "Example Levels"
nav_order: 3
---

# Example Levels

The product comes with two levels in `Content/AnimeVolumetricSky/Maps` and one example actor for multiplayer in
`Content/AnimeVolumetricSky/Examples`. Open the levels from the Content Browser (double-click). The first time, the
editor compiles the sky's shaders; the sky shows when that is done.

| What | Where | Start here when you want to |
|---|---|---|
| The tutorial level | `Maps/L_AVS_Tutorial` | learn the steps of [Quick Start](QuickStart.md) by doing them in a level |
| The demo lake | `Maps/L_AVS_Demo` | see the sky through the day and in every weather, and switch things with a control panel at play |
| The multiplayer example | `Examples/BP_AVS_ExampleSkySync` | keep the sky the same for every player (place it in any level with the rig) |

## The tutorial level (L_AVS_Tutorial)

The level opens with no sky and no light: you place the sky yourself. A path leads past nine signs: an opening sign,
then 1 to 8.

| Sign | What you do there |
|---|---|
| 1 | place `BP_AVS_SkyRig` |
| 2 | make it night |
| 3 | make it rain, and turn the wind |
| 4 | change the colour set and the cloud quality |
| 5 | press Play |
| 6 | set the exposure |
| 7 | let your game move the time and the weather |
| 8 | use your own lights instead of the rig's |

- The signs show without any light. Three grey blocks by the path (a cube, a pillar, a slab) show the light: the sun,
  the moon and the lightning.
- Fly with the mouse and W A S D in the viewport (or press Play and walk) to go from sign to sign.
- To start over, delete what you placed, or open the level again without saving it.

The steps on the signs are the steps of [Quick Start](QuickStart.md), sections 2 to 6.

![The tutorial level after placing the rig (sign 1)](img/examples/tutorial_rig_placed.jpg)

## The demo lake (L_AVS_Demo)

A lake with one cabin on stilts, low ridges on the horizon and water to the horizon. `BP_AVS_SkyRig` is already placed
(**SkyRig** in the Outliner) and **DemoLake** holds the water, the cabin, the ridges and the post process.

To try in the editor:

1. Select **SkyRig** and change **Time Of Day**, **Palette** or **Cloud Quality** in its Details panel: the sky changes
   without pressing Play.
2. Press **Play**. A control panel is at the top left; click its buttons with the mouse. It moves the time, the clock,
   the day length, the weather, the colour set, the quality and the view, and shows the rig's three events as they come.
3. The panel's **Showcase look** button takes the demo's post process (bloom, lens flares, Lumen) and extra fog off and
   puts them back, so you can see the product as placed.

![The demo lake at play, with the control panel](img/examples/demo_panel.jpg)

What each row of the panel does, and what the showcase look adds, is in [Quick Start](QuickStart.md), section 4.

Things in the lake that you can reuse:

| Asset | What to read in it |
|---|---|
| `Demo/WBP_AVS_DemoPanel` | how a game takes over the time and the weather: open it, **Graph**, and read the comments of **Set Game Holds** and **Step Game** |
| `Demo/M_AVS_DemoWater` | how your own material reads the sky's values (`MPC_AVS`: flow seconds, wind, rain) |
| `Demo/BP_AVS_DemoLake` | the post process of the showcase look (**ShowcasePost**) |

The demo's water, cabin and ridges are examples: they are not needed for the sky.

## The multiplayer example (BP_AVS_ExampleSkySync)

To try it in the demo lake:

1. Open `Maps/L_AVS_Demo` and drag `Examples/BP_AVS_ExampleSkySync` into the level (anywhere).
2. Next to the **Play** button, open the menu (**⋮**): **Number of Players** 2, **Net Mode** *Play As Listen Server*.
3. Press **Play**. In both windows, pick the same view with the panel: the clouds, the colours and the rain are the same.
4. In the server's window, move the time slider: the client's sky follows within a moment.

What it sends and how to read its graph: [Multiplayer](Multiplayer.md).
