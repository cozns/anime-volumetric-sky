---
title: "Quick Start"
nav_order: 2
---

# Quick Start

Anime Volumetric Sky is a sky for Unreal Engine 5.8: a sky colour that follows the time of day, clouds with stepped light
that you can fly the camera under, a moon and stars, weather (clear, cloudy, rain, snow, storm) with rain and snow, and
four colour sets. It is content only: no C++, no plugins and no project settings to change.

This page takes you from an empty level to a working sky, shows how to make it night or rain in the editor, how to set
the exposure, the two example levels, and how your game takes over the time and the weather.

## 1. Add the product to your project

1. Add the product to your project from Fab (or, with the editor closed, copy the folder `AnimeVolumetricSky` into your
   project's `Content` folder).
2. Open the project. In the Content Browser you now have `Content/AnimeVolumetricSky`:

| Folder | What is in it |
|---|---|
| `Blueprints` | `BP_AVS_SkyRig` (everything in one actor), `BP_AVS_Sky`, `BP_AVS_Clock`, `BP_AVS_WeatherCycle`, `BP_AVS_Precipitation` |
| `Data` | colour sets `DA_AVS_Palette_*`, weather presets `DA_AVS_Weather_*`, the weather order `DA_AVS_WeatherCycle_Default` |
| `Materials` | `MI_AVS_Sky` (cloud shape and light), `MI_AVS_Rain`, `MI_AVS_Snow` |
| `Maps` | `L_AVS_Tutorial` (numbered signs: try these steps in the level itself), `L_AVS_Demo` (the lake demo with a control panel) (section 4) |
| `Demo`, `Examples` | the Blueprints and meshes of the demo and the tutorial level; `Examples/BP_AVS_ExampleSkySync`, the multiplayer example ([Multiplayer](Multiplayer.md)) |

The first time you open a level with the sky, the editor compiles its shaders; the sky shows when that is done.

To learn by doing, open **`Maps/L_AVS_Tutorial`** first: numbered signs take you through sections 2 to 6 in the level
itself (section 4).

## 2. Put the sky in a new level

There are three ways:

- **Basic + the rig** (`BP_AVS_SkyRig`, 2.1): one actor that brings its own sun (Directional Light), Sky Light,
  Exponential Height Fog, the sky, a clock, a weather cycle and rain and snow, already linked. Its values are in its own
  Details panel. Use it when the level has no lighting of its own yet.
- **Empty Level + the rig** (2.2): the same in a level with nothing in it.
- **The parts** (2.3): keep your level's own sun, sky light and fog, and place `BP_AVS_Sky` (plus the clock, the weather
  cycle and the rain and snow if you want them) and link it to them.

Do not keep another sky in the same level (Sky Atmosphere, Volumetric Cloud, `BP_Sky_Sphere`, the Basic template's
`SM_SkySphere`). The product does not delete anything by itself.

### 2.1 From "Basic", with the rig

1. **File > New Level > Basic > Create.**
2. In the **Outliner**, select these (Ctrl+click) and press **Delete**:

| Actor in the Basic level | What to do |
|---|---|
| `SkyAtmosphere` | delete |
| `VolumetricCloud` | delete |
| `SM_SkySphere` | delete (the template's own sky dome) |
| `DirectionalLight` | delete (the rig has its own sun) |
| `SkyLight` | delete (the rig has its own) |
| `ExponentialHeightFog` | delete (the rig has its own) |
| `Floor` | keep |
| `PlayerStart` | keep |

{: start="3"}
3. In the **Content Browser**, open `AnimeVolumetricSky/Blueprints` and drag **`BP_AVS_SkyRig`** into the viewport.
4. In the **Details** panel, set its **Location** to `0, 0, 0` (the sky is a large sphere around the actor; keep it near
   the middle of your level).

What you should see: a blue morning sky (9:00) with clouds and a lit floor, without pressing Play. Press **Play** and
the day goes round and the weather changes by itself.

![Basic level with BP_AVS_SkyRig](img/quickstart_basic_rig.png)

### 2.2 From "Empty Level", with the rig

1. **File > New Level > Empty Level > Create.** The level has nothing in it.
2. Drag **`BP_AVS_SkyRig`** into the viewport and set its **Location** to `0, 0, 0`.

What you should see: the same sky; there is no ground yet (add your own).

![Empty Level with BP_AVS_SkyRig](img/quickstart_empty_rig.png)

### 2.3 Keep your own sun, sky light and fog (the parts)

1. Start from your level (or **File > New Level > Basic**).
2. Delete `SkyAtmosphere`, `VolumetricCloud` and `SM_SkySphere` (or `BP_Sky_Sphere`). Keep the Directional Light, the
   Sky Light and the Exponential Height Fog.
3. Select the **Directional Light**: **Mobility = Movable**. Select the **Sky Light**: **Mobility = Movable** and
   **Real Time Capture** on. (In the Basic level both are already set this way.)
4. Drag **`BP_AVS_Sky`** (`Blueprints`) into the viewport, Location `0, 0, 0`. In its Details, under **Sky > Links**:

| Value | Set to |
|---|---|
| Sun Light | your Directional Light |
| Sky Light | your Sky Light |
| Fog | your Exponential Height Fog |
| Drive Fog | on (the fog then takes the sky's colours; with it off, a fog made for Sky Atmosphere shows a black band below the horizon) |
| Fog Base Density, Weather Fog Scale | as on the rig (section 3, "More fog") |

{: start="5"}
5. Optional parts. Drag them in and set their links in the Details panel:

| Part | Link |
|---|---|
| `BP_AVS_Clock` | Clock > Links > **Sky** = your `BP_AVS_Sky` |
| `BP_AVS_WeatherCycle` | Weather Cycle > Links > **Sky** = your sky, **Clock** = your clock (Table is already `DA_AVS_WeatherCycle_Default`) |
| `BP_AVS_Precipitation` | Precipitation > Links > **Sky** = your sky |

What you should see: the sky, and your Directional Light turns to the sun of the sky's time.

![Basic level with its own lights and BP_AVS_Sky](img/quickstart_basic_parts.png)

The sky changes only what you link. For a linked light, each of direction, colour, intensity and specular can be turned
off (**Drive Light Direction**, **Drive Light Color**, **Drive Light Intensity**, **Drive Light Specular**).

## 3. Change the sky in the editor (the rig's Details panel)

Select the rig (**SkyRig** in the Outliner). Its values are right there in the **Details** panel; the sky, the light,
the fog and the rain and snow change as you type, without pressing Play. The values stay as you set them when you save,
open the level again or press Play.

| Section | Value | What it does |
|---|---|---|
| Sky Rig > Time | Time Of Day | the hour in the editor and at the start of play (0 to 24) |
| | Clock Running | at play the rig's clock moves the time (on by default). Off: the rig does not move the time |
| | Day Length Minutes | real minutes of one game day |
| Sky Rig > Weather | Auto Weather | the weather moves by itself in the order of Weather Table (on by default; the editor shows the table's weather). Off: the rig does not change the weather and shows Manual Weather |
| | Manual Weather | **used when Auto Weather is off**: the weather in the editor and at the start of play (`DA_AVS_Weather_*`) |
| | Manual Cloud Coverage | **used when Auto Weather is off**: 0 clear to 1 overcast, default 0.4 (the weather's own lowest coverage lifts it) |
| | Weather Table | the weather order while Auto Weather is on (`DA_AVS_WeatherCycle_Default`) |
| | Auto Resume Seconds | when Auto Weather is turned on during play, the seconds the weather takes to move back to the table's |
| Sky Rig > Look | Palette | the colour set (`DA_AVS_Palette_*`) |
| | Cloud Quality | 0 low, 1 medium, 2 high (default). Section 8 |
| | Sky Material Asset | the material instance with the cloud shape (`MI_AVS_Sky` or your copy) |
| | Match Exposure Compensation | section 5 |
| | Sun Disk Strength, Moon Disk Strength | how many times the screen white the sun and moon disks are drawn (default 16 and 4), so bloom and lens flares catch them. Only the disks change; the sky, the clouds and the horizon keep the colour set's colours. 1 draws them at the screen white |
| Sky Rig > Flow | Wind Direction Deg, Wind Speed | where and how fast the clouds flow (0 north, 90 east); the rain slants with them |
| | Cloud Seed | the cloud layout |
| | Moon Phase | how full the moon is: 0 new, 0.25 first quarter, 0.5 full, 0.75 last quarter. Not the hours the moon is up: the moon rises in the east about 18:00 and sets in the west about 6:00 |
| Sky Rig > Fog | Drive Fog | the sky sets the density and colour of the rig's Fog component (on by default). Off: the sky leaves the fog as you set it |
| | Fog Base Density | fog added at every hour and in every weather, in the same units as the fog's own Fog Density (default 0) |
| | Weather Fog Scale | how much the weather changes the fog (default 1; 0: the weather does not change it) |

**Make it night:** Time Of Day = `0`.

**Make it rain (two steps):** turn **Auto Weather** off, then set **Manual Weather** to `DA_AVS_Weather_Rain`. (While
Auto Weather is on, the table decides the weather and Manual Weather is not used.)

**See the wind direction:** make it rain first, then turn **Wind Direction Deg**: the rain slants toward it at once, while
the clouds move too slowly to see the direction in the editor.

Note: depending on the combination of your lights' **Forward Shading Priority** values, the editor may show a yellow
warning while lightning flashes.

**More fog:** raise **Fog Base Density** (try `0.02` to `0.05`) and keep **Drive Fog** on. The fog density is
Fog Base Density + the weather's fog x **Weather Fog Scale**, so rain and storms still thicken it on top of yours and
clear weather goes back to your base. Shape the fog on the rig's **Fog** component (Fog Height Falloff, Start Distance,
Fog Max Opacity, Volumetric Fog, and the reach of the sun-side light: Directional Inscattering Exponent and Start
Distance). The sky sets the density and two colours: the **Fog Inscattering Color** is the sky's colour just above the
horizon away from the sun (at night, the moon), and the **Directional Inscattering Color** adds what the sky has more
toward the sun, so the fog melts into the sky at the horizon: bluish white by day, warm toward an evening sun, dark
blue at night, and grey in rain.
How much each weather adds is the Fog Density of the weather presets (`DA_AVS_Weather_*`; duplicate one to change it).
Turn **Drive Fog** off only when your game sets the fog itself: the rig's Fog then shows its own values, which start at
the engine's defaults (Fog Density 0.02, a black Fog Inscattering Color), so set its colour too.

The rig's sun light, sky light and fog are its own components: select **Sun**, **SkyLight** or **Fog** in the Details
panel and change their settings there (shadows, Source Angle, the fog's height falloff and so on). The sky sets the sun
light's direction, colour, intensity and specular and the fog's density and colours; those follow the sky.

Values the rig does not list (Moon Lighting, the light drive switches, the rain and snow) are in its child
actors: select **Sky**, **Clock**, **WeatherCycle** or **Precipitation** in the Details panel and open its **Child Actor
Template**. Values the rig lists are always given by the rig: change them on the rig, not in the template.

## 4. The example levels

Open them from `AnimeVolumetricSky/Maps`. Start with the tutorial level.

| Level | What it shows |
|---|---|
| `L_AVS_Tutorial` | the steps of this page on numbered signs, to try in the level: it opens with no sky and no light, and you place `BP_AVS_SkyRig` yourself (sign 1) |
| `L_AVS_Demo` | the lake demo: `BP_AVS_SkyRig` and a control panel at play |

### The tutorial level

- The level has a ground, a Player Start and nine signs along a path: an opening sign, then 1 to 8 (place the rig, night,
  rain and wind, colour set and quality, Play, exposure, your game, your own lights). The signs show without any light.
  Three grey blocks by the path (a cube, a pillar, a slab) show the light: the sun, the moon and the lightning.
- Do the steps in order on the level itself. To start over, delete what you placed, or open the level again without
  saving it.
- Fly with the mouse and W A S D in the viewport (or press Play and walk) to go from sign to sign.

### The demo lake and its control panel

The lake has one cabin on stilts, low ridges on the horizon and water to the horizon. The water mirrors the sky, the
cabin and the ridges at a low angle and shows its own blue-green (the sky's light, greyer in bad weather) when you look
down. Long and short waves travel every way, so the water moves but the pattern as a whole does not drift one way, with
rougher and calmer patches. The weather sets the waves (the rig's Wind Speed times the weather's wind; the direction does
not show on the water): calm in Clear and Snow, windy in Cloudy, and in Rain and Storm the waves lie down under rings of
drops that fall at random places. The sun and the moon stretch into a glitter path, and the water calms down toward the
horizon. All of it is made from the sky's own Flow Seconds, so every player sees the same
water, and Sequencer and Movie Render Queue give the same pictures. The water material (`Demo/M_AVS_DemoWater`) is an
example of reading the sky's values (`MPC_AVS`: Flow Seconds, wind, rain) in your own material; the strength of the waves
and the rings, the mirror and the water's colours are parameters of `Demo/MI_AVS_DemoWater` (hover a parameter for what it
does). The cabin's windows glow
at night and a light beside them lights the rain. View goes through the wide lake, the cabin, the sunset, the moon, the
cabin's deck and the sky straight up.

**The showcase look (what is the product, what the demo adds).** The lake opens with the demo's showcase look on. The
panel's **Showcase look** button takes it off and puts it back, so you can see what you get by placing the product as it
is. With it off, the picture is the product as placed (the colours the product is checked with).

| Added by the showcase look | Where it is | To get it in your level |
|---|---|---|
| Bloom 1.0, lens flares (intensity 0.5, threshold 30: only the sun throws them), vignette 0.35, chromatic aberration 0.25, saturation and contrast x1.08 and x1.06 | the post process **ShowcasePost** of **DemoLake** (over its plain post process, which fixes the exposure and has no bloom) | a Post Process Volume (Infinite Extent) with the same values |
| Lumen global illumination and reflections | the same post process (Global Illumination and Reflections: Lumen, Lumen reflection quality 2), so it works without changing the project settings | the same values in your Post Process Volume, or your project's settings |
| More fog: the far ridges hazed on a clear day | **SkyRig** in this level: **Fog Base Density** 0.012, and its **Fog** component's **Fog Max Opacity** 0.85 (the sky sphere is not fogged out) | the same values on your rig (section 3, "More fog") |

The sun disk is drawn 16 times the screen white (**Sun Disk Strength**, section 3) by the product itself, so the bloom
and the lens flares catch the sun in any level. The exposure stays manual at 0 in both looks.

The water is a lit, smooth surface: the engine's reflection draws the sky, the clouds, the cabin and the ridges in it
(Lumen with the showcase look; with it off, what your project uses, such as screen space reflections), so the fog, the
shadows and the light lie on the water as on everything else. Where a reflection finds nothing, it shows the sky light's
capture of the sky (the lake's rig captures it at 512 for sharper clouds). The water draws only its own glitter under
the sun and the moon and its own colour where it does not mirror.

- In the editor, select **SkyRig** and change the values of section 3 (the water and the mountains follow at play; in the
  editor, select **DemoLake** and press **Sync To Rig** in its Details after changing the palette or the quality).
- Press **Play**. The control panel is at the top left; click its buttons with the mouse (nothing is mapped to keys).
  It is a table: each row has the item on the left, its value now in the middle and its button or slider on the right.

| Row of the panel | Value | Control |
|---|---|---|
| Time and weather | who moves the time and the weather now: held by the rig, or held by this panel | **Let this panel hold** / **Let the rig hold**: the rig: its clock and its weather cycle run. The game: the rig's clock and auto weather are off, and the panel passes the hour and the weather to the rig, as your game would |
| Time | the hour | slider |
| Clock | on / off: the day goes round or not | **Turn off** / **Turn on** |
| Day length | the minutes of a day | slider |
| Weather | the weather now (while it changes: from -> to); "(auto)" while the weather cycle runs | Clear, Cloudy, Rain, Snow, Storm: turn Auto Weather off and move to that weather over the seconds two rows below |
| Auto weather | on / off: the rig's weather cycle (while the rig holds the weather) | **Turn off** / **Turn on** |
| Weather buttons move over | seconds | slider |
| Palette, Quality, View | the colour set, the cloud quality, the camera | **Next** |
| Showcase look | on / off: the demo's post process and fog (above) | **Turn off** / **Turn on** |
| Lightning heard, Day changed heard, Weather change finished heard, Last notice | the rig's three events (lightning, day changed, weather change finished): how many came, and the last one | — |
| Panel | | **Hide panel** (then **Show panel** at the top left): hide the panel for pictures |

When the holder changes, nothing jumps: the new holder goes on from the hour, the clouds and the weather of that moment.

## 5. Exposure (night that looks like night)

Neither the sky nor the rig has a post process: the exposure is yours. A new level has no post process, so the engine's
**auto exposure** is on. It works with the sky (the exposure settles within about 2 seconds of play), but it brightens
the dark night sky to a light grey-blue and darkens a bright day, so the sky's colours move away from the colour set.
For the colour set's colours, use a manual exposure:

1. In the editor, select the rig and set **Time Of Day** to `0` (night).
2. **Place Actors > Volumes > Post Process Volume** (drag it into the level). In its Details:
   - **Post Process Volume Settings > Infinite Extent (Unbound)**: on.
   - **Lens > Exposure > Metering Mode**: tick it and choose **Manual**.
   - **Lens > Exposure > Apply Physical Camera Exposure**: tick it and leave it off.
   - **Lens > Exposure > Exposure Compensation**: tick it and set `0`.
3. The night sky now has the colour set's night colours (dark blue, the moon and stars). `0` is the value the colour sets
   are made for, day and night; the demo lake's post process (`DemoLake > PostProcess`) is set this way and is a
   working example.
4. If your lit objects are too dark or too bright at night, change **Exposure Compensation** (steps of 0.5) and set the
   rig's **Match Exposure Compensation** (Sky Rig > Look) to the same value: the sky then keeps the colour set's colours
   while your objects follow the exposure. (With the parts, it is **Sky > Look > Match Exposure Compensation** on
   `BP_AVS_Sky`.)
5. Set Time Of Day back (for example `12`) and check the day: with the same exposure, the day sky is the colour set's
   day colours.

With auto exposure keep **Match Exposure Compensation** at `0`. The strength of the sun and moon light is **Light
Intensity Scale** on the sky (lux for a light energy of 1).

## 6. Let your game move the time and the weather

Turn the rig's two switches off (**Clock Running** and **Auto Weather**, in the Details panel or from your Blueprint with
**Set Clock Running** and **Set Auto Weather**); the rig then moves nothing by itself. Call the rig's functions:

| Function (on `BP_AVS_SkyRig`) | What it does |
|---|---|
| Set Time Of Day (New Time Of Day, New Flow Seconds, Set Flow) | the hour (and the cloud flow when Set Flow is on). Call it as your time moves (each frame or on a timer) |
| Change Weather (New Weather, Seconds) | turns Auto Weather off and moves from the weather now to New Weather over Seconds |
| Set Weather Now (New Weather) | the same at once |
| Set Cloud Coverage | the coverage while Auto Weather is off |
| Set Clock Running, Set Auto Weather | give the time / the weather back to the rig (it goes on from where the sky is, without a jump) |
| Set Day Length, Set Palette, Set Cloud Quality | as in the Details panel |
| Get Time Of Day, Get Flow Seconds | the hour and the flow now (to go on from them when your game takes over) |

The demo lake's control panel (`Demo/WBP_AVS_DemoPanel`) is a working example: open it, **Graph**, and read the
comments of **Set Game Holds** and **Step Game**. Its game keeps only three numbers (the hour and the flow it started
from, and the seconds since), and everything follows from them.

### Events

| Actor | Event | When |
|---|---|---|
| `BP_AVS_SkyRig` (or `BP_AVS_Sky`) | On Lightning Struck (Strength) | a lightning flash starts |
| `BP_AVS_SkyRig` (or `BP_AVS_Clock`) | On Day Changed (New Day) | the day number changes |
| `BP_AVS_SkyRig` (or `BP_AVS_WeatherCycle`) | On Change Finished (New Weather) | a weather change ends |

In any Blueprint with a reference to the rig, drag from the reference and choose **Assign On Lightning Struck** (or
**Bind Event to ...**). The demo's control panel (`Demo/WBP_AVS_DemoPanel`) does this for all three on the rig. With the parts, bind
the same events on `BP_AVS_Sky`, `BP_AVS_Clock` and `BP_AVS_WeatherCycle`: the rig's own **Event Graph** does this for
its sky, clock and weather cycle.

### Sequencer and Movie Render Queue

To move the time, the clouds or the wind in a cutscene or a render, key them in Sequencer: see [Cinematics](Cinematics.md).

### Multiplayer

The sky is drawn only from the values passed, so every machine that passes the same values sees the same sky (clouds,
weather and lightning). With the rig's clock and weather cycle, give everyone the same elapsed seconds (the clock's
**Elapsed Seconds**) and the same settings and tables. When your game holds the time, replicate the values it passes (in
the control panel everything follows from three numbers). [Multiplayer](Multiplayer.md) shows what to send, with an example actor
that does it (`Examples/BP_AVS_ExampleSkySync`).

## 7. Changing the look (where to start)

Three worked examples (a colour set, a weather, the clouds) are in [Customize the Look](CustomizeLook.md); every value with its tooltip is in
[Reference](Reference.md).

| To change | Open |
|---|---|
| the colours of the sky through the day | a colour set `Data/DA_AVS_Palette_*` (four: SummerBlue, Pastel, GoldenNostalgia, Fantasy); set it as the rig's **Palette** |
| a weather | a weather preset `Data/DA_AVS_Weather_*` (Clear, Cloudy, Rain, Snow, Storm) |
| the order and length of the weathers | `Data/DA_AVS_WeatherCycle_Default` and its rows `DA_AVS_WeatherCycleEntry_*` (Snow has weight 0 in the default order: it comes only with Change Weather or your own table) |
| the cloud shape and light | duplicate `Materials/MI_AVS_Sky` and set it as the rig's **Sky Material Asset** |
| the rain and snow | duplicate `MI_AVS_Rain` / `MI_AVS_Snow` and set them on `BP_AVS_Precipitation` |

## 8. Quality

**Cloud Quality**: 0 low, 1 medium, 2 high (default). It sets how many steps the cloud is marched with. The colours and
shapes are the same at every level; what changes is the cloud edges:

| Level | Cloud edges |
|---|---|
| 2 high (default) | the finest |
| 1 medium | a little coarser |
| 0 low | fine dots along the edges, like a screen tone (some like it) |

What each level costs on the GPU, and how to make the sky lighter: [Performance & Quality](Performance.md).

## 9. When something is wrong

| What you see | Check |
|---|---|
| No sky, or the engine's sky | another sky is still in the level (Sky Atmosphere, Volumetric Cloud, `SM_SkySphere`, `BP_Sky_Sphere`); the shaders are still compiling (wait) |
| The sky is far off or cut | the sky actor (or the rig) is far from where you look: set its Location near the middle of your level |
| Far mountains fade into the sky | the sky is a sphere of about 10 km around the sky actor (or the rig); things beyond it fade: raise the actor's Scale (2 doubles the sphere; the sky looks the same) |
| Too dark or too bright, the night is light grey | auto exposure: section 5 |
| I set Manual Weather and nothing changed | Auto Weather is on: turn it off (section 3) |
| A value I set in a Child Actor Template goes back | the rig gives that value: set it on the rig (section 3) |
| Things blow out white at night | your Directional Light is not linked to the sky, so it keeps the sun's strength at midnight while auto exposure brightens the dark night: link it in **Sky > Links > Sun Light** (or use the rig) |
| A black band below the horizon | your fog has no colour without Sky Atmosphere: turn on the sky's **Drive Fog**, or set the fog's colours yourself |
| The light does not follow the sun | link the Directional Light in **Sky > Links > Sun Light** and set it **Movable** |
| No rain or snow | place `BP_AVS_Precipitation` and set its **Sky** (the rig has its own); the weather must be Rain, Snow or Storm |
| Rain under a roof | keep **Shelter** on in `BP_AVS_Precipitation`; the roof map is made again every **Shelter Update Seconds** — call **Refresh Shelter** after building or breaking a roof |
| Snow never comes | the default weather order has no snow: use Change Weather or your own table |

## 10. Tested with

- Unreal Engine 5.8 on Windows, DirectX 12 (SM6), desktop.
- The default rendering settings of a new Blank project (Lumen), and a project with no settings at all.
- Levels made from **Basic** and **Empty Level**.

Not tested in this version: mobile, VR, Forward Shading, projects with Lumen turned off, Open World (World Partition)
levels.
