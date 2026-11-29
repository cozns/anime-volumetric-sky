---
title: "Customize the Look"
nav_order: 4
---

# Customize the look

Three examples, from start to finish: a colour set of your own, a weather of your own, and the clouds' shape and light
(with the fog and the sun disk). Every step names the asset and the value; the pictures are the demo lake
(`Maps/L_AVS_Demo`) before and after, taken by a tool with exactly these steps and values.

**Work on copies, never on the product's assets.** An update of the product from Fab writes its own assets again and
your changes to them would be lost. Make a folder of your own (here `Content/MySky`), copy the product's asset there,
and point the rig at the copy.

To copy an asset: in the Content Browser, drag it onto your folder and choose **Copy Here**, then rename the copy (F2).

## Example 1: a colour set of your own (a rose dusk)

A colour set (`DA_AVS_Palette_*`) gives the sky its colour for every hour. Its colours are **colour curves**: one curve
per part of the sky, with a key every few hours. The curves are read through a **curve atlas** (`CA_AVS_Palette_*`), and
the colour set points at both.

![Which curve colours what](img/customize/ex1_keys_labels.jpg)

| Curve (row of the atlas) | What it colours |
|---|---|
| 0 `Zenith` | the top of the sky |
| 1 `Horizon` | the sky near the horizon; also how bright the hour is (the weather's haze, the fog, the rain and snow follow it) |
| 2 `SunGlow` | the glow around the sun |
| 3 `Sun` | the sun disk and the colour of the sunlight |
| 4 `CloudLight` | the lit step of the clouds |
| 5 `CloudMid` | the middle step of the clouds |
| 6 `CloudShadow` | the shadow step of the clouds |
| 7 `CloudRim` | the bright rim on the cloud edges facing the sun |
| 8 `Scalars` | not colours: R cloud softness, G cloud glow, B how many stars show, A sun energy |

The moon and the stars are numbers on the colour set itself (`MoonColor`, `StarCount`, ...; see [Reference](Reference.md)).

The curve's time is the hour divided by 24: 0.25 is 6:00, 0.5 is noon, **0.75 is 18:00**.

Before (Summer Blue at 18:00) and after:

![Summer Blue at 18:00](img/customize/ex1_before.jpg)
![The rose dusk at 18:00](img/customize/ex1_after.jpg)

Steps:

1. Make the folder `Content/MySky`.
2. Copy these five assets of `AnimeVolumetricSky/Data` into it and rename the copies:

| Product asset | Your copy |
|---|---|
| `DA_AVS_Palette_SummerBlue` | `DA_MySky_Palette_RoseDusk` |
| `CA_AVS_Palette_SummerBlue` | `CA_MySky_Palette_RoseDusk` |
| `C_AVS_SummerBlue_Zenith` | `C_MySky_RoseDusk_Zenith` |
| `C_AVS_SummerBlue_Horizon` | `C_MySky_RoseDusk_Horizon` |
| `C_AVS_SummerBlue_CloudLight` | `C_MySky_RoseDusk_CloudLight` |

   Copy only the curves you change; the others stay the product's.
{: start="3"}
3. Open each copied curve (double-click). The curve editor shows four lines (R, G, B, A). On each of R, G and B, click
   the key at time **0.75** and type its value:

| Curve | R, G, B at 0.75 (18:00) |
|---|---|
| `C_MySky_RoseDusk_Zenith` | (0.33, 0.2, 0.55) |
| `C_MySky_RoseDusk_Horizon` | (0.95, 0.47, 0.62) |
| `C_MySky_RoseDusk_CloudLight` | (1, 0.72, 0.8) |

   Leave A as it is. The values are the colour you see (sRGB, 0 to 1). If you make a **Horizon** key brighter than the
   brightest one (noon), also raise the colour set's **Horizon Peak Luminance**, or the fog and rain get too bright.
{: start="4"}
4. Open `CA_MySky_Palette_RoseDusk`. Under **Gradient Curves**, set row 0 to `C_MySky_RoseDusk_Zenith`, row 1 to
   `C_MySky_RoseDusk_Horizon` and row 4 to `C_MySky_RoseDusk_CloudLight`. Keep the order of the rows and keep
   **Disable All Adjustments** on.
5. Open `DA_MySky_Palette_RoseDusk`. Set **Atlas** to `CA_MySky_Palette_RoseDusk`, **Zenith Curve** to
   `C_MySky_RoseDusk_Zenith` and **Horizon Curve** to `C_MySky_RoseDusk_Horizon`.
6. Select the rig and set **Palette** (Sky Rig | Look) to `DA_MySky_Palette_RoseDusk`. Set **Time Of Day** to 18 to see it.

To shape a whole new day, change the keys at other times the same way (the keys are at 0, 4.5, 6, 8, 12, 16, 18, 19.5
and 24 h); you can also add keys.

## Example 2: a weather of your own (drizzle)

A weather preset (`DA_AVS_Weather_*`) says how a weather changes the sky: how cloudy at least, how dark, the rain, the
fog, the lightning. The weather order (`DA_AVS_WeatherCycle_Default`) is a list of rows; each row is a preset with a
weight (how often it comes) and a range of cloud coverage.

Before (Rain) and after (the drizzle):

![Rain](img/customize/ex2_before.jpg)
![Drizzle](img/customize/ex2_after.jpg)

Steps:

1. Copy into `Content/MySky` and rename:

| Product asset | Your copy |
|---|---|
| `DA_AVS_Weather_Rain` | `DA_MySky_Weather_Drizzle` |
| `DA_AVS_WeatherCycleEntry_Rain` | `DA_MySky_WeatherCycleEntry_Drizzle` |
| `DA_AVS_WeatherCycle_Default` | `DA_MySky_WeatherCycle` |

{: start="2"}
2. Open `DA_MySky_Weather_Drizzle` and set:

| Value | Drizzle | What it does |
|---|---|---|
| `CoverageMin` | 0.6 | the least cloud coverage while it drizzles |
| `RainAmount` | 0.25 | how much rain (1: as much as the rain and snow's particle count allows) |
| `SkyDarkness` | 0.3 | how far the sky moves toward Sky Tint |
| `CloudDarkness` | 0.3 | how far the clouds move toward Cloud Tint |
| `Sunlight` | 0.7 | how much of the sunlight is left |
| `Haze` | 0.6 | how much haze toward the horizon |
| `FogDensity` | 0.004 | the fog this weather adds (times the rig's Weather Fog Scale) |
| `WindSpeedScale` | 0.6 | the rain's slant (wind speed multiplier) |

{: start="3"}
3. Open `DA_MySky_WeatherCycleEntry_Drizzle` and set:

| Value | | |
|---|---|---|
| `Preset` | `DA_MySky_Weather_Drizzle` | the weather of this row |
| `Weight` | 2 | how often it comes, against the other rows' weights |

{: start="4"}
4. Open `DA_MySky_WeatherCycle`. Under **Entries**, add a row (+) and set it to `DA_MySky_WeatherCycleEntry_Drizzle`.
5. Select the rig and set **Weather Table** (Sky Rig | Weather) to `DA_MySky_WeatherCycle`. With **Auto Weather** on,
   the drizzle now comes in the order like the others.
6. To call it from your game: the rig's **Change Weather** (New Weather `DA_MySky_Weather_Drizzle`, Seconds 10). To see
   it in the editor: turn **Auto Weather** off and set **Manual Weather** to `DA_MySky_Weather_Drizzle`.

## Example 3: the clouds' shape and light, the rain, the fog and the sun disk

The clouds' shape and light are the numbers of the sky material instance `Materials/MI_AVS_Sky`. Copy it, change the
copy, and set the rig's **Sky Material Asset** (Sky Rig | Look) to the copy.

Two looks: tall puffy summer clouds, and a thin high layer with streaks.

![The product's clouds](img/customize/ex3_before.jpg)
![Puffy](img/customize/ex3_puffy.jpg)
![Thin and high](img/customize/ex3_thin.jpg)

Steps:

1. Copy `MI_AVS_Sky` into `Content/MySky` twice and rename the copies `MI_MySky_Sky_Puffy` and `MI_MySky_Sky_Thin`.
2. Open `MI_MySky_Sky_Puffy`, tick and set:

| Value | Puffy | What it does |
|---|---|---|
| `cloud_thickness_m` | 3600 | how thick the cloud layer is (m) |
| `cloud_column_span` | 0.5 | lower: the clouds reach the top of the layer sooner (taller clouds) |
| `cloud_top_roundness` | 3 | 1 a cone, 2 a round head, higher: steep sides and a flat top |
| `cloud_detail_amount` | 3.5 | how lumpy the edges are |
| `cloud_shade_mid_at` | 0.42 | light below this is the shadow step |
| `cloud_shade_light_at` | 0.6 | light above this is the lit step |

{: start="3"}
3. Open `MI_MySky_Sky_Thin`, tick and set:

| Value | Thin | What it does |
|---|---|---|
| `cloud_base_m` | 2500 | the height of the cloud bottoms (m) |
| `cloud_thickness_m` | 700 | how thick the cloud layer is (m) |
| `cloud_tile_m` | 14000 | the size of the cloud pattern (m): larger, bigger clouds further apart |
| `cloud_edge_soft_px` | 14 | how soft the edges are (screen pixels) |
| `cloud_detail_amount` | 1 | how lumpy the edges are |
| `streak_amount` | 1 | the thin streaks high in the sky |

{: start="4"}
4. Select the rig and set **Sky Material Asset** to one of the copies.

What each value does, three steps of one value with the others left (the middle is the product's):

![Cloud size](img/customize/sweep_tile.jpg)
![Cloud height](img/customize/sweep_base.jpg)
![Cloud thickness](img/customize/sweep_thickness.jpg)
![Cloud tops](img/customize/sweep_roundness.jpg)
![The lit step](img/customize/sweep_light_at.jpg)
![The shadow step](img/customize/sweep_mid_at.jpg)
![Edge softness](img/customize/sweep_edge_soft.jpg)
![Edge detail](img/customize/sweep_detail.jpg)
![High streaks](img/customize/sweep_streaks.jpg)

### The rain and snow

The rain and snow are the material instances `MI_AVS_Rain` and `MI_AVS_Snow`. Copy `MI_AVS_Rain` into `Content/MySky`
as `MI_MySky_Rain` and set:

| Value | Longer, brighter streaks | What it does |
|---|---|---|
| `streak_seconds` | 0.3 | the streak's length is the fall speed times this |
| `max_add` | 1.5 | how much light one streak adds at most |

Then select the rig, choose its **Precipitation** component, and under **Child Actor Template** set **Rain Material
Asset** to `MI_MySky_Rain` (the snow: **Snow Material Asset**).

![The product's rain](img/customize/ex3_rain_before.jpg)
![Longer, brighter streaks](img/customize/ex3_rain_after.jpg)
![Rain streak length](img/customize/sweep_rain_streak.jpg)

More values of the rain and snow instances:

| Value | Rain / Snow | What it does |
|---|---|---|
| `faint_strength` | 0.4 / – | how much the streaks brighten the sky behind them (they only add light, never darken) |
| `refraction_strength` | 1.5 / – | how much a streak picks up the light around it (bright windows and lamps glow through the rain) |
| `near_share` | 0.4 / 0.8 | the share of the drops or flakes that fall close to the camera (in front of near walls, large on the screen) |
| `near_box` | 0.35 / 0.42 | how close: the size of that near box against the whole box |
| `snow_color` | – / (2, 2, 2, 1) | the flakes' colour; above 1 they show brighter than a white sky |
| `size_min`, `size_max` | – / 0.032, 0.04 | the flakes' size in metres |
| `near_fade_min`, `near_fade_max` | – / 3, 5 | the flakes closer than this (metres) fade out, so none is drawn large right in front of the camera |

### Rain clouds, the storm and the lightning

Under rain, snow and storm the clouds show lit tops, mid tones and shade instead of one grey, and the weather's fog stays low.
Two values of a weather preset do this (copy `DA_AVS_Weather_Rain` as in Example 2 and change the copy):

| Value (weather preset) | Rain | What it does |
|---|---|---|
| `CloudForm` | 0.8 | 0 to 2: the light inside the clouds is spread over the shadow, mid and light steps (0: as the darkness and tint leave them; snow and storm 1) |
| `FogFalloffScale` | 5 | how much faster the weather's fog thins with height (above 1 the fog stays low: the far hills are hazed, the clouds above stay clear; 1 changes nothing) |

How far the light is spread, for every weather, is in the sky material instance (copy `MI_AVS_Sky` as above; each
value has a tooltip): `avs_form_rise` (0.5: how far the light leans to the height inside the cloud, for lit tops and dark
hollows), `avs_form_stretch` (1: how much the light is spread over the three steps; 0 leaves a thick overcast layer in
one or two steps), `avs_form_from` and `avs_form_to` (0.065 and 0.365: the light values that become the darkest and the
brightest; raise `avs_form_from` for more shadow, lower `avs_form_to` for more light), `avs_form_light_contrast` (0.5: how
far the light colour moves away from the mid colour; 0 keeps the palette's light colour). The shapes come from the
clouds themselves: no pattern is laid over them.

Each lightning flash lights one spot inside the clouds; the spot moves with every flash (from Flow Seconds and the cloud
seed, so every machine sees the same). The sky's values (on the rig: its **Sky** component, **Child Actor Template**):
`LightningSpotShare` (0.8: the share of the flash in the spot; 0 brightens the whole sky evenly),
`LightningSpotRadiusDeg` (9) and `LightningSpotGain` (8: the spot's brightness at its middle).

### The fog and the sun disk

These are the rig's own values (no copy needed): select the rig.

| Value (on the rig) | Here | What it does |
|---|---|---|
| `FogBaseDensity` | 0.03 | fog at every hour and in every weather (the same units as the fog's Fog Density) |
| `WeatherFogScale` | 2 | how much the weather adds to the fog (times the preset's Fog Density; 0: the weather adds none) |
| `FogHeightFalloff` | 0.2 (the product's) | how fast the fog thins with height in fair weather (rain, snow and storm multiply it by their Fog Falloff Scale) |
| `SunDiskStrength` | 32 | how many times the screen white the sun disk is drawn (with bloom it glows) |

![The product's fog and sun](img/customize/ex3_rig_before.jpg)
![More fog, a stronger sun](img/customize/ex3_rig_after.jpg)
![Fog base](img/customize/sweep_fog_base.jpg)
![Weather fog scale in rain](img/customize/sweep_fog_scale.jpg)
![Sun disk strength](img/customize/sweep_sun_disk.jpg)

The fog's start distance and volumetric fog are on the rig's **Fog** component; the sky sets its density, its height
falloff and its colour.

## Where to look next

Every value of the colour set, the weather preset and the rig, with its tooltip: [Reference](Reference.md).
