---
title: "Reference"
nav_order: 7
---

# Reference: variables and functions

Every variable, event and function of the product's Blueprints, with what each one is for (the text of its tooltip). This page is made from the Blueprints themselves, so it matches the product.

Variables in a category ending in *Internal* are the Blueprint's own state; do not set them. Functions named `AVS_*` are math helpers.

- [BP_AVS_SkyRig](#bp_avs_skyrig) — the rig you place (sky, clock, weather cycle, rain and snow, sun, sky light, fog)
- [BP_AVS_Sky](#bp_avs_sky) — the sky actor (the parts form: link your own light, sky light and fog)
- [BP_AVS_Clock](#bp_avs_clock) — the clock (moves the time of day)
- [BP_AVS_WeatherCycle](#bp_avs_weathercycle) — the weather cycle (moves the weather in the order of a table)
- [BP_AVS_Precipitation](#bp_avs_precipitation) — rain and snow
- [PDA_AVS_Palette](#pda_avs_palette) — a colour set (data asset class; the DA_AVS_Palette_* assets)
- [PDA_AVS_Weather](#pda_avs_weather) — a weather preset (data asset class; the DA_AVS_Weather_* assets)
- [PDA_AVS_WeatherCycle](#pda_avs_weathercycle) — a weather table (data asset class)
- [PDA_AVS_WeatherCycleEntry](#pda_avs_weathercycleentry) — a row of a weather table (data asset class)
- [BP_AVS_ExampleSkySync](#bp_avs_exampleskysync) — example: the game's side for multiplayer (Multiplayer.md)
- [BP_AVS_DemoLake](#bp_avs_demolake) — the demo lake
- [WBP_AVS_DemoPanel](#wbp_avs_demopanel) — the demo's control panel

## BP_AVS_SkyRig

`/Game/AnimeVolumetricSky/Blueprints/BP_AVS_SkyRig` — the rig you place (sky, clock, weather cycle, rain and snow, sun, sky light, fog)

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `TimeOfDay` | Sky Rig\|Time | 9.0 | Hour of the day, 0 to 24: the hour the editor shows and play starts at. With Clock Running on, the time moves on from it. |
| `bClockRunning` | Sky Rig\|Time | true | The rig's clock moves the time (Day Length Minutes per game day). Off: the rig does not move the time; your game calls Set Time Of Day. |
| `DayLengthMinutes` | Sky Rig\|Time | 24.0 | Real minutes of one game day for the rig's clock. 0 or less keeps the hour. |
| `bAutoWeather` | Sky Rig\|Weather | true | The weather moves by itself in the order of Weather Table (the editor and the start of play show the table's weather). Off: the rig does not change the weather and uses Manual Weather and Manual Cloud Coverage. |
| `ManualWeather` | Sky Rig\|Weather | DA_AVS_Weather_Clear | Used when Auto Weather is off: the weather the editor shows and play starts with (a PDA_AVS_Weather). Empty is clear. |
| `ManualCloudCoverage` | Sky Rig\|Weather | 0.4 | Used when Auto Weather is off: the cloud coverage, 0 to 1 (the weather's Coverage Min lifts it). |
| `WeatherTable` | Sky Rig\|Weather | DA_AVS_WeatherCycle_Default | The weather order used while Auto Weather is on (a PDA_AVS_WeatherCycle). |
| `AutoResumeSeconds` | Sky Rig\|Weather | 5.0 | When Auto Weather is turned on during play, seconds the weather takes to move from the weather now to the table's. |
| `Palette` | Sky Rig\|Look | DA_AVS_Palette_SummerBlue | The colour set (a PDA_AVS_Palette data asset). |
| `CloudQuality` | Sky Rig\|Look | 2 | Cloud quality: 0 low, 1 medium, 2 high (default; view steps of the cloud march). Low shows fine dots along the cloud edges, like a screen tone; it is the lightest. |
| `SkyMaterialAsset` | Sky Rig\|Look | MI_AVS_Sky | The sky material instance (cloud shape and light). Duplicate MI_AVS_Sky to make your own. |
| `MatchExposureCompensation` | Sky Rig\|Look | 0.0 | With a manual exposure (Post Process Volume > Exposure: Metering Mode Manual, Apply Physical Camera Exposure off), set this to its Exposure Compensation so the sky shows the palette colours. With auto exposure keep 0. |
| `SunDiskStrength` | Sky Rig\|Look | 16.0 | How many times the screen white the sun disk is drawn, so bloom and lens flares catch it (the disk only: the sky, the clouds and the horizon keep the palette colours). 1 draws it at the screen white. |
| `MoonDiskStrength` | Sky Rig\|Look | 4.0 | How many times the screen white the moon disk is drawn (the disk only). 1 draws it at the screen white. |
| `WindDirectionDeg` | Sky Rig\|Flow | 90.0 | Direction the clouds flow and the rain slants toward, degrees. 0 north, 90 east. To see it in the editor, make it rain first (on the rig: Auto Weather off, Manual Weather Rain) and turn this. |
| `WindSpeed` | Sky Rig\|Flow | 30.0 | Speed of the clouds, 0 to 100 m/s. |
| `CloudSeed` | Sky Rig\|Flow | 0 | Seed of the cloud layout. |
| `MoonPhase` | Sky Rig\|Flow | 0.5 | Moon phase (how full the moon is), 0 to 1 (wrapped): 0 new, 0.25 first quarter, 0.5 full, 0.75 last quarter. Not the hours the moon is up: it rises in the east about 18:00 and sets in the west about 6:00. |
| `bDriveFog` | Sky Rig\|Fog | true | The sky sets the density, height falloff and colours of the rig's Fog component: Fog Base Density + the weather's fog x Weather Fog Scale, coloured as the sky just above the horizon (away from the sun; its sun-side light toward the sun's side). Off: the sky leaves the fog as you set it on the Fog component. |
| `FogBaseDensity` | Sky Rig\|Fog | 0.0 | Fog density added at every hour and in every weather, in the Exponential Height Fog's Fog Density units (the number you would give the fog). Raise it for more fog; the weather still adds its own on top. Shape the fog (start distance, volumetric fog) on the rig's Fog component; its height falloff comes from Fog Height Falloff while Drive Fog is on. |
| `FogHeightFalloff` | Sky Rig\|Fog | 0.2 | With Drive Fog on: the Fog component's Fog Height Falloff in fair weather. Rain, snow and storm multiply it by their Fog Falloff Scale, so their fog stays low and the clouds above stay clear. |
| `WeatherFogScale` | Sky Rig\|Fog | 1.0 | How much the weather changes the fog: multiplies the weather preset's Fog Density (rain and storm add fog, clear adds none). 0: the weather does not change the fog, which stays at Fog Base Density. |
| `SkyActor` | Sky Rig\|Parts | None | The sky actor of the rig (its Sky child), found by Connect. |
| `ClockActor` | Sky Rig\|Parts | None | The clock of the rig (its Clock child), found by Connect. |
| `CycleActor` | Sky Rig\|Parts | None | The weather cycle of the rig (its Weather Cycle child), found by Connect. |
| `PrecipitationActor` | Sky Rig\|Parts | None | The rain and snow of the rig (its Precipitation child), found by Connect. |

### Events (event dispatchers)

| Event | Passes | Description |
|---|---|---|
| `OnChangeFinished` | `NewWeather` | Called once when a weather change (Change Weather, or the move back to the table) ends, with the weather it moved to. |
| `OnDayChanged` | `NewDay` | Called once when the day number changes while the rig's clock runs, with the new day. |
| `OnLightningStruck` | `Strength` | Called once when a lightning flash starts, with its strength (0 to 1). The rig passes on its sky's notice. |

### Functions

| Function | Inputs | Outputs | What it does |
|---|---|---|---|
| `ChangeWeather` | `NewWeather`, `Seconds` | — | Turns Auto Weather off and moves from the weather now to New Weather over Seconds. On Change Finished is called at the end. |
| `Connect` | — | — | Internal: links the parts. The sky drives the rig's own sun light, sky light and fog; the clock, the weather cycle and the rain and snow drive or read the sky. |
| `FinishResume` | — | — | Internal: called when the move back to the table ends; the table goes on. |
| `GetFlowSeconds` | — | `Seconds` | Returns the sky's Flow Seconds now (the time the cloud flow is drawn at). |
| `GetTimeOfDay` | — | `Hour` | Returns the hour the sky shows now (0 to 24). |
| `PushSettings` | — | — | Gives the sky the rig's look, flow and fog values. A new cloud material makes a new dynamic material instance. |
| `SetAutoWeather` | `bNewAuto` | — | On: moves from the weather now to the table's weather over Auto Resume Seconds, then the table goes on. Off: the weather stays where it is. |
| `SetClockRunning` | `bNewRunning` | — | Starts or stops the clock. Started, it goes on from the sky's hour and Flow Seconds (the clouds do not jump); with Auto Weather on, the weather moves to the table's weather of the new time over Auto Resume Seconds. |
| `SetCloudCoverage` | `NewCloudCoverage` | — | Sets the cloud coverage used while Auto Weather is off (0 clear to 1 overcast). The weather's Coverage Min can raise it. |
| `SetCloudQuality` | `NewQuality` | — | Sets the cloud quality: 0 low, 1 medium, 2 high. |
| `SetDayLength` | `NewDayLengthMinutes` | — | Sets the real minutes of one game day. The hour now stays. |
| `SetDriveFog` | `bNewDriveFog` | — | On: the sky sets the fog's density and colours. Off: the sky leaves the Fog component as it is, for your game to set. |
| `SetFogBaseDensity` | `NewFogBaseDensity` | — | Sets Fog Base Density and passes it to the sky, which redraws. Sequencer calls this when Fog Base Density is keyed. |
| `SetManualCloudCoverage` | `NewManualCloudCoverage` | — | The same as Set Cloud Coverage. Sequencer calls this when Manual Cloud Coverage is keyed. |
| `SetMatchExposureCompensation` | `NewMatchExposureCompensation` | — | Sets Match Exposure Compensation and passes it to the sky, which redraws. Sequencer calls this when Match Exposure Compensation is keyed. |
| `SetMoonDiskStrength` | `NewMoonDiskStrength` | — | Sets Moon Disk Strength and passes it to the sky, which redraws. Sequencer calls this when Moon Disk Strength is keyed. |
| `SetMoonPhase` | `NewMoonPhase` | — | Sets Moon Phase and passes it to the sky, which redraws. Sequencer calls this when Moon Phase is keyed. |
| `SetPalette` | `NewPalette` | — | Swaps the colour set (a DA_AVS_Palette asset). |
| `SetSunDiskStrength` | `NewSunDiskStrength` | — | Sets Sun Disk Strength and passes it to the sky, which redraws. Sequencer calls this when Sun Disk Strength is keyed. |
| `SetTimeOfDay` | `NewTimeOfDay`, `NewFlowSeconds`, `bSetFlow` | — | Sets the hour (and Flow Seconds when Set Flow is on). While the clock runs, it goes on from there; while it is stopped, the sky shows that hour. |
| `SetWeatherFogScale` | `NewWeatherFogScale` | — | Sets Weather Fog Scale and passes it to the sky, which redraws. Sequencer calls this when Weather Fog Scale is keyed. |
| `SetWeatherNow` | `NewWeather` | — | Turns Auto Weather off and changes to New Weather at once. |
| `SetWindDirectionDeg` | `NewWindDirectionDeg` | — | Sets Wind Direction Deg and passes it to the sky, which redraws. Sequencer calls this when Wind Direction Deg is keyed. |
| `SetWindSpeed` | `NewWindSpeed` | — | Sets Wind Speed and passes it to the sky, which redraws. Sequencer calls this when Wind Speed is keyed. |
| `StartResume` | — | — | Internal: starts the move back to the table's weather of the time now, over Auto Resume Seconds. |
| `UpdateResume` | — | — | Internal: while moving back to the table, moves the cloud coverage along with the weather. |

## BP_AVS_Sky

`/Game/AnimeVolumetricSky/Blueprints/BP_AVS_Sky` — the sky actor (the parts form: link your own light, sky light and fog)

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `TimeOfDay` | Sky\|Inputs | 12.0 | Hour of the day, 0 to 24 (wrapped). 0 is midnight, 12 is noon. |
| `CloudCoverage` | Sky\|Inputs | 0.0 | Cloud amount, 0 clear to 1 overcast. |
| `WindDirectionDeg` | Sky\|Inputs | 0.0 | Direction the clouds flow and the rain slants toward, degrees. 0 north, 90 east. To see it in the editor, make it rain first (on the rig: Auto Weather off, Manual Weather Rain) and turn this. |
| `WindSpeed` | Sky\|Inputs | 0.0 | Speed of the clouds, 0 to 100 m/s. |
| `FlowSeconds` | Sky\|Inputs | 0.0 | Unbroken time for the cloud flow and the star twinkle, in seconds. The same value gives the same sky on every machine. |
| `CloudSeed` | Sky\|Inputs | 0 | Seed of the cloud layout. |
| `MoonPhase` | Sky\|Inputs | 0.5 | Moon phase (how full the moon is), 0 to 1 (wrapped): 0 new, 0.25 first quarter, 0.5 full, 0.75 last quarter. Not the hours the moon is up: it rises in the east about 18:00 and sets in the west about 6:00. |
| `CloudDriftM` | Sky\|Inputs | (0.0, 0.0) | Added to the cloud offset, metres (X north, Y east). A game whose wind changes adds up direction x speed x time here itself (Wind Speed 0) so the clouds do not jump. |
| `Palette` | Sky\|Look | DA_AVS_Palette_SummerBlue | The colour set (a PDA_AVS_Palette data asset). |
| `SkyMaterialAsset` | Sky\|Look | MI_AVS_Sky | The sky material instance (cloud shape and light). Duplicate MI_AVS_Sky to make your own. |
| `CloudQuality` | Sky\|Look | 2 | Cloud quality: 0 low, 1 medium, 2 high (default; view steps of the cloud march). Low shows fine dots along the cloud edges, like a screen tone; it is the lightest. |
| `MatchExposureCompensation` | Sky\|Look | 0.0 | With a manual exposure (Post Process Volume > Exposure: Metering Mode Manual, Apply Physical Camera Exposure off), set this to its Exposure Compensation so the sky shows the palette colours. 0 matches the demo level. With auto exposure keep 0: the sky then follows your exposure like any lit object. |
| `SunDiskStrength` | Sky\|Look | 16.0 | How many times the screen white the sun disk is drawn, so bloom and lens flares catch it (the disk only: the sky, the clouds and the horizon keep the palette colours). 1 draws it at the screen white. |
| `MoonDiskStrength` | Sky\|Look | 4.0 | How many times the screen white the moon disk is drawn (the disk only). 1 draws it at the screen white. |
| `SunPathRotationDeg` | Sky\|Look | 0.0 | Turns the path of the sun, moon and stars around the up axis, degrees. |
| `Weather` | Sky\|Inputs | None | The weather now (a PDA_AVS_Weather data asset). Empty is clear (changes nothing). |
| `WeatherNext` | Sky\|Inputs | None | The weather to move to. Empty: stays at Weather. |
| `WeatherBlend` | Sky\|Inputs | 0.0 | 0 is Weather, 1 is Weather Next (clamped). Move it over your own time to change the weather. |
| `bLinearWeatherCurve` | Sky\|Look | false | Blend the weather straight with Weather Blend. Off (default): an S-curve, slow at both ends. |
| `LightningColor` | Sky\|Look | (0.86, 0.9, 1.0, 1.0) | Colour the sky and clouds flash with lightning. |
| `LightningBrightness` | Sky\|Look | 0.16 | Brightness the lightning adds at full strength. |
| `LightningSkyShare` | Sky\|Look | 0.5 | Share of the lightning on the sky without clouds (the clouds get all of it). |
| `LightningSpotShare` | Sky\|Look | 0.8 | Share of a lightning flash that lights one spot inside the clouds; the rest brightens the whole sky. The spot moves with each flash (from Flow Seconds and the seed, the same on every machine). 0 brightens the whole sky evenly. |
| `LightningSpotRadiusDeg` | Sky\|Look | 9.0 | Radius of the spot the lightning lights in the clouds, degrees. |
| `LightningSpotGain` | Sky\|Look | 8.0 | Brightness at the middle of the lightning spot, times Lightning Brightness. |
| `SunLight` | Sky\|Links | None | Directional light that follows the sun (and the moon at night). Empty: no light is touched. |
| `bDriveLightDirection` | Sky\|Links | true | Turn the linked light toward the sun or moon. |
| `bDriveLightColor` | Sky\|Links | true | Set the linked light's colour. |
| `bDriveLightIntensity` | Sky\|Links | true | Set the linked light's intensity. |
| `bDriveLightSpecular` | Sky\|Links | true | Lower the linked light's specular when the clouds cover the sun. |
| `bMoonLighting` | Sky\|Links | true | At night the linked light follows the moon. Off: the night light intensity is 0. |
| `LightIntensityScale` | Sky\|Links | 3.1 | Light intensity (lux) for a light energy of 1 (the palette's sun energy, the moonlight energy). |
| `SunSpecularScale` | Sky\|Links | 1.0 | Specular scale of the linked light when the sun is clear. |
| `SkyLight` | Sky\|Links | None | Sky light to recapture when the sky changes. Empty: not touched. |
| `bRecaptureSkyLight` | Sky\|Links | true | Recapture the linked sky light when the sky changes. |
| `Fog` | Sky\|Links | None | Height fog for the weather. Empty: not touched. |
| `bDriveFog` | Sky\|Links | false | Set the linked fog's density and colours (off by default): the density is Fog Base Density + the weather's fog x Weather Fog Scale; the colour is the sky's just above the horizon away from the sun, and the sun-side light (Directional Inscattering Color) brings it to the sky's toward the sun. Off: the fog keeps what you set on it. |
| `FogBaseDensity` | Sky\|Links | 0.0 | With Drive Fog on: fog density added at every hour and in every weather, in the Exponential Height Fog's Fog Density units (the number you would give the fog). Raise it for more fog; the weather still adds its own on top. |
| `FogHeightFalloff` | Sky\|Links | 0.2 | With Drive Fog on: the fog's Fog Height Falloff in fair weather. The weather multiplies it by its Fog Falloff Scale (rain, snow and storm keep their fog low, so the clouds above stay clear). |
| `WeatherFogScale` | Sky\|Links | 1.0 | With Drive Fog on: how much the weather changes the fog (multiplies the weather preset's Fog Density). 0: the weather does not change the fog, which stays at Fog Base Density. |
| `bLightningLight` | Sky\|Links | true | Light the scene with lightning (the Lightning Light component, no shadows). Off: the component stays dark and hidden. Depending on the combination of your lights' Forward Shading Priority values, the editor may show a yellow warning while lightning flashes. |
| `LightningLightEnergy` | Sky\|Links | 0.9 | Energy of the lightning light at full strength (times Light Intensity Scale). |
| `LightningLightColor` | Sky\|Links | (0.8, 0.86, 1.0, 1.0) | Colour of the lightning light. |
| `CurrentWeather` | Sky\|Outputs | None | The blended weather now (Weather to Weather Next at the blend), made at play. Its Coverage Min is the blend of the two; Current Coverage is the coverage drawn. |

### Events (event dispatchers)

| Event | Passes | Description |
|---|---|---|
| `OnLightningStruck` | `Strength` | Called once when a lightning flash starts, with its strength (0 to 1). Bind to it to play the thunder. |

### Functions

| Function | Inputs | Outputs | What it does |
|---|---|---|---|
| `ApplyClock` | — | — | Internal: redraws only what moves with the time and Flow Seconds (the brightness of the hour, the time and flow values in MPC_AVS, the lightning, and the linked light, sky light and fog). The other inputs stay as they are. |
| `ApplyPalette` | — | — | Internal: copies the colour set (Palette) to the sky material: its colour key atlas and its numbers. |
| `ApplySky` | — | — | Internal: gives the sky material the colour set, the cloud quality, the exposure the colours are made for and the strength of the sun and moon disks. |
| `ApplyTimeBrightness` | — | — | Internal: the brightness of the hour (the horizon now against the brightest horizon of the day) and the haze colour of the hour. |
| `ApplyWeather` | — | — | Internal: gives the sky material Weather and Weather Next blended by Weather Blend. An empty Weather is clear; an empty Weather Next stays at Weather. |
| `DriveFog` | — | — | Internal: sets the density of the linked fog while Drive Fog is on: Fog Base Density plus the weather's fog density times Weather Fog Scale. |
| `DriveFogColour` | — | — | Internal: sets the colours of the linked fog while Drive Fog is on: the sky's colour just above the horizon, away from the sun (or the moon at night) and toward it, so the fog meets the sky. |
| `DriveLight` | — | — | Internal: turns and colours the linked light: the sun, else the moon when Moon Lighting is on, times the weather's sunlight. |
| `DriveSkyLightAndFog` | — | — | Internal: finds the sky light and fog to drive: the components of the linked actors, or the rig's own when no actor is linked. |
| `RefreshLightningBin` | `Bin` | — | Internal: finds the last lightning flash in the time bins before this one. |
| `SetClockInputs` | `NewTimeOfDay`, `NewFlowSeconds`, `bSetFlow` | — | For a clock: sets the hour (and Flow Seconds when Set Flow is on) and redraws what moves with the time, only when one of them changed. |
| `SetCloudCoverage` | `NewCloudCoverage` | — | Sets Cloud Coverage and redraws when it changed. Sequencer calls this when Cloud Coverage is keyed. |
| `SetCloudDrift` | `NewCloudDriftM` | — | Sets Cloud Drift M (the metres your game added up) and redraws when it changed. |
| `SetFlowSeconds` | `NewFlowSeconds` | — | Sets Flow Seconds and redraws when it changed. Sequencer calls this when Flow Seconds is keyed. |
| `SetFogBaseDensity` | `NewFogBaseDensity` | — | Sets Fog Base Density and sets the fog again when it changed (the rest of the sky stays). Sequencer calls this when Fog Base Density is keyed. |
| `SetMatchExposureCompensation` | `NewMatchExposureCompensation` | — | Sets Match Exposure Compensation and redraws when it changed. Sequencer calls this when Match Exposure Compensation is keyed. |
| `SetMoonDiskStrength` | `NewMoonDiskStrength` | — | Sets Moon Disk Strength and redraws when it changed. Sequencer calls this when Moon Disk Strength is keyed. |
| `SetMoonPhase` | `NewMoonPhase` | — | Sets Moon Phase and redraws when it changed. Sequencer calls this when Moon Phase is keyed. |
| `SetPalette` | `NewPalette` | — | Swaps the colour set (a DA_AVS_Palette asset) and redraws. |
| `SetSkyInputs` | `NewTimeOfDay`, `NewCloudCoverage`, `NewWindDirectionDeg`, `NewWindSpeed`, `NewFlowSeconds`, `NewCloudSeed`, `NewMoonPhase` | — | Sets the inputs (the hour, cloud coverage, wind direction and speed, Flow Seconds, cloud seed and moon phase) and redraws only when one of them changed. |
| `SetSunDiskStrength` | `NewSunDiskStrength` | — | Sets Sun Disk Strength and redraws when it changed. Sequencer calls this when Sun Disk Strength is keyed. |
| `SetTimeOfDay` | `NewTimeOfDay` | — | Sets the hour and redraws when it changed. |
| `SetWeather` | `NewWeather`, `NewWeatherNext`, `NewWeatherBlend` | — | Sets Weather, Weather Next and Weather Blend and redraws when one of them changed. |
| `SetWeatherBlend` | `NewWeatherBlend` | — | Sets Weather Blend and redraws when it changed. Sequencer calls this when Weather Blend is keyed. |
| `SetWeatherFogScale` | `NewWeatherFogScale` | — | Sets Weather Fog Scale and sets the fog again when it changed (the rest of the sky stays). Sequencer calls this when Weather Fog Scale is keyed. |
| `SetWeatherInputs` | `NewWeather`, `NewWeatherNext`, `NewWeatherBlend`, `NewCloudCoverage` | — | For a weather cycle: sets the weather (now, next and the blend) and the cloud coverage, and redraws once when one of them changed. |
| `SetWindDirectionDeg` | `NewWindDirectionDeg` | — | Sets Wind Direction Deg and redraws when it changed. Sequencer calls this when Wind Direction Deg is keyed. |
| `SetWindSpeed` | `NewWindSpeed` | — | Sets Wind Speed and redraws when it changed. Sequencer calls this when Wind Speed is keyed. |
| `UpdateLightning` | — | — | Internal: the lightning strength and the start of the last flash now, from Flow Seconds and the cloud seed, so every machine sees the same flashes. |
| `WriteFlow` | — | — | Internal: writes the cloud offset (with Cloud Drift M) and the streak flow, worked out in double precision. |
| `WriteInputs` | — | — | Internal: writes the inputs to MPC_AVS (the sky, the rain and snow and your own materials read them). |

Math helpers: `AVS_HasStrike`, `AVS_LightningPulse`, `AVS_LightningUnit`, `AVS_PathDirection`, `AVS_PickInt64`, `AVS_SeedMix`, `AVS_SeedUnits`, `AVS_ShiftRightLogical`, `AVS_SmoothStep`, `AVS_StrikeStart`, `AVS_Wrap`, `AVS_Wrap32`

## BP_AVS_Clock

`/Game/AnimeVolumetricSky/Blueprints/BP_AVS_Clock` — the clock (moves the time of day)

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `Sky` | Clock\|Links | None | The sky actor (BP_AVS_Sky) this clock drives. |
| `bRunning` | Clock | true | While on, every frame adds the time and passes the hour (and Flow Seconds) to the sky. Off: nothing is written (turn it off when your game sets the time). |
| `DayLengthMinutes` | Clock | 24.0 | Real minutes of one game day. 0 or less keeps the hour at Start Hour. |
| `StartHour` | Clock | 9.0 | The hour at Elapsed Seconds 0. Changing it while running moves only the hour (the clouds do not jump). |
| `ElapsedSeconds` | Clock | 0.0 | Real seconds passed. The clock's only state: give everyone the same value in multiplayer. |
| `bFlowDriven` | Clock | true | Also pass Flow Seconds (= Elapsed Seconds) to the sky. Off: your game moves Flow Seconds. |
| `Day` | Clock\|Outputs | 0 | The day number now (floor of the hours passed since hour 0 of day 0, over 24). |

### Events (event dispatchers)

| Event | Passes | Description |
|---|---|---|
| `OnDayChanged` | `NewDay` | Called once when the day number changes while the clock runs, with the new day. |

### Functions

| Function | Inputs | Outputs | What it does |
|---|---|---|---|
| `Advance` | `DeltaSeconds` | — | Moves the clock on by Delta Seconds while it runs, passes the hour to the sky and calls On Day Changed when the day changes. Tick calls it every frame. |
| `GetDay` | — | `Day` | Returns the day number now. |
| `GetHour` | — | `Hour` | Returns the hour now (0 to 24). |
| `WriteSky` | — | — | Internal: passes the hour and Flow Seconds to the sky (it redraws only when they changed). Warns once when Sky is empty. |

Math helpers: `AVS_DayAt`, `AVS_HourAt`, `AVS_HoursPassed`

## BP_AVS_WeatherCycle

`/Game/AnimeVolumetricSky/Blueprints/BP_AVS_WeatherCycle` — the weather cycle (moves the weather in the order of a table)

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `Sky` | Weather Cycle\|Links | None | The sky actor (BP_AVS_Sky) this cycle drives (Weather, Weather Next, Weather Blend and Cloud Coverage). |
| `Clock` | Weather Cycle\|Links | None | A clock (BP_AVS_Clock): its Elapsed Seconds picks the weather. Empty: the cycle adds up its own time. |
| `bRunning` | Weather Cycle | true | Auto: while on, the weather and coverage of the time go to the sky. Change To turns it off. |
| `Table` | Weather Cycle | DA_AVS_WeatherCycle_Default | The weather order (a PDA_AVS_WeatherCycle: slot length, transition, seed, rows). |
| `UpdateSeconds` | Weather Cycle | 0.05 | How often the weather is looked at, in seconds (a timer; the cycle does not run every frame). 0: never (call Advance yourself). |
| `ElapsedSeconds` | Weather Cycle | 0.0 | Seconds the cycle has added up when Clock is empty. Give everyone the same value in multiplayer. |

### Events (event dispatchers)

| Event | Passes | Description |
|---|---|---|
| `OnChangeFinished` | `NewWeather` | Called once when a Change To move ends, with the weather it moved to. |

### Functions

| Function | Inputs | Outputs | What it does |
|---|---|---|---|
| `Advance` | `DeltaSeconds` | — | Moves the weather on by Delta Seconds: a Change To move goes on; otherwise, while Running, the table's weather of the time goes to the sky. The timer calls it every Update Seconds. |
| `AdvanceChange` | `DeltaSeconds` | — | Internal: moves a Change To move on by Delta Seconds and finishes it at the end. |
| `ChangeTo` | `NewWeather`, `Seconds` | — | Turns Running off and moves from the weather now to New Weather over Seconds (0: at once). On Change Finished is called at the end. |
| `Evaluate` | `Elapsed`, `Table`, `bLinear` | `HasStep`, `Slot`, `PreviousIndex`, `CurrentIndex`, `Blend`, `PreviousCoverage`, `CurrentCoverage`, `Coverage` | Returns the table's weather after Elapsed seconds: the slot, the rows before and now, the blend between them and the cloud coverage. Has Step is off when no row has weight. |
| `FinishChange` | — | — | Internal: ends a Change To move (the sky stays at the new weather) and calls On Change Finished once. |
| `GetElapsedSeconds` | — | `Seconds` | Returns the clock's Elapsed Seconds, or the cycle's own when Clock is empty. |
| `UpdateNow` | — | — | Internal: the timer's step, every Update Seconds. |
| `WriteSchedule` | — | — | Internal: passes the table's weather and cloud coverage of the time to the sky (it redraws only when they changed). |

Math helpers: `AVS_BlendAt`, `AVS_EntryIndex`, `AVS_EntryWeight`, `AVS_SeedMix`, `AVS_ShiftRightLogical`, `AVS_SlotCoverage`, `AVS_SlotOf`, `AVS_SlotSeconds`, `AVS_TotalWeight`, `AVS_Unit`

## BP_AVS_Precipitation

`/Game/AnimeVolumetricSky/Blueprints/BP_AVS_Precipitation` — rain and snow

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `Sky` | Precipitation\|Links | None | The sky actor (BP_AVS_Sky). Left out of the shelter map (the rain and snow read its weather from MPC_AVS). |
| `BoxHalfM` | Precipitation | (16.0, 16.0, 10.0) | Half the size of the box around the camera where rain and snow fall, in metres (X, Y across, Z up). |
| `bShelter` | Precipitation\|Shelter | true | Keep rain and snow out from under roofs: a depth map of the scene from above the camera. |
| `ShelterResolution` | Precipitation\|Shelter | 256 | Texels across the shelter map (the map is the box and a step around it). |
| `ShelterUpdateSeconds` | Precipitation\|Shelter | 0.5 | Make the shelter map again this often (buildings placed or broken show up). Call Refresh Shelter to do it at once. |
| `ShelterFollowSeconds` | Precipitation\|Shelter | 0.1 | How often the map checks whether the camera moved a step (it is made again when it moved). |
| `ShelterStepM` | Precipitation\|Shelter | 1.0 | The map moves on a grid of whole texels of about this many metres (the roof edges do not shimmer). |
| `RainMaterialAsset` | Precipitation | MI_AVS_Rain | The rain material instance (amount per particle count, size, speed, colour). Duplicate MI_AVS_Rain to make your own. |
| `SnowMaterialAsset` | Precipitation | MI_AVS_Snow | The snow material instance. Duplicate MI_AVS_Snow to make your own. |

### Functions

| Function | Inputs | Outputs | What it does |
|---|---|---|---|
| `FollowCamera` | — | — | Internal: keeps the shelter map under the camera (moved in whole texels) and makes it again when it moved. |
| `RefreshShelter` | — | — | Makes the shelter map again now. Call it when you place or remove a roof or a building. |
| `SetupMaterials` | — | — | Internal: gives the rain and snow materials of the particle mesh their shelter map. |
| `SetupShelter` | — | — | Internal: at play, makes the shelter map and starts its two timers (no tick). This actor and the sky are not roofs. |
| `ShelterSizeCm` | — | `Width`, `Depth`, `Above` | Returns the width and depth of the shelter map and how far above the camera its middle is, in centimetres. |

## PDA_AVS_Palette

`/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Palette` — a colour set (data asset class; the DA_AVS_Palette_* assets)

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `Atlas` | Palette\|Curves | None | The colour keys of the time of day (one row per curve). The sky material reads it. |
| `SunCurve` | Palette\|Curves | None | The sun colour over the day (time 0..1 = 0..24 h), for the sun light. Also a row of the atlas. |
| `ScalarsCurve` | Palette\|Curves | None | Cloud softness (R), cloud glow (G), star visibility (B) and sun energy (A) over the day. |
| `HorizonCurve` | Palette\|Curves | None | The horizon colour over the day, for the brightness of the time (weather haze, fog, rain and snow). |
| `ZenithCurve` | Palette\|Curves | None | The zenith colour over the day (a row of the atlas), for the fog's colour just above the horizon. |
| `SunGlowCurve` | Palette\|Curves | None | The sun's glow colour over the day (a row of the atlas), for the fog's colour toward the sun. |
| `NoonElevationDeg` | Palette\|Sky | 0.0 | Height of the sun at noon, in degrees. |
| `SkyLightFadeDeg` | Palette\|Sky | 0.0 | After sunset, the clouds lose the sun's light while the sun sinks this many degrees. |
| `SkyLightHandoverDeg` | Palette\|Sky | 0.0 | The light on the clouds passes to the moon while the sun sinks to this many degrees. |
| `SunDiskRadiusDeg` | Palette\|Sky | 0.0 | Radius of the sun disk, in degrees. |
| `SunDiskIntensity` | Palette\|Sky | 0.0 | Brightness of the sun disk (times the sun colour). |
| `SunGlowSharpness` | Palette\|Sky | 0.0 | How tight the glow around the sun is. Higher keeps it closer to the sun. |
| `HorizonFalloff` | Palette\|Sky | 0.0 | How the zenith colour turns into the horizon colour. Lower keeps the horizon colour higher. |
| `MoonDiskRadiusDeg` | Palette\|Moon | 0.0 | Radius of the moon disk, in degrees. 0 draws no moon. |
| `MoonDiskIntensity` | Palette\|Moon | 0.0 | Brightness of the moon disk (times the moon colour). |
| `MoonGlowSharpness` | Palette\|Moon | 0.0 | How tight the glow around the moon is. |
| `MoonDayOpacity` | Palette\|Moon | 0.0 | Opacity of the moon disk in bright hours, when the stars are not visible. |
| `MoonOffsetHours` | Palette\|Moon | 0.0 | Hours the moonrise is late. 0 rises at 18 h, 2 at 20 h. |
| `MoonRiseFadeDeg` | Palette\|Moon | 0.0 | The moonlight and glow grow from 0 until the moon is this many degrees high. |
| `StarCount` | Palette\|Stars | 0 | About how many stars the whole sky has. 0 draws no stars. |
| `StarBigShare` | Palette\|Stars | 0.0 | Share of big stars (0..1). |
| `StarBigScale` | Palette\|Stars | 0.0 | Radius multiplier of the big stars. |
| `StarTwinkle` | Palette\|Stars | 0.0 | How much the stars twinkle (0..1). 0 does not twinkle. |
| `StarHorizonFadeDeg` | Palette\|Stars | 0.0 | Stars start fading below this elevation, in degrees. |
| `StarSeed` | Palette\|Stars | 0 | Seed of the star layout (separate from the cloud seed). |
| `StarMinRadiusPx` | Palette\|Stars | 0.0 | Smallest star radius on screen, in pixels; smaller stars are drawn this size and dimmer. |
| `MoonColor` | Palette\|Moon | (0.0, 0.0, 0.0, 0.0) | Colour of the moon disk. |
| `MoonGlowColor` | Palette\|Moon | (0.0, 0.0, 0.0, 0.0) | Colour added near the moon. |
| `StarColorA` | Palette\|Stars | (0.0, 0.0, 0.0, 0.0) | One end of the star colours. |
| `StarColorB` | Palette\|Stars | (0.0, 0.0, 0.0, 0.0) | The other end of the star colours. |
| `StarRadiusDeg` | Palette\|Stars | (0.0, 0.0) | Radius of the small (X) and large (Y) stars, in degrees. |
| `StarBrightness` | Palette\|Stars | (0.0, 0.0) | Brightness of the dim (X) and bright (Y) stars. |
| `StarTwinkleSpeed` | Palette\|Stars | (0.0, 0.0) | Twinkle speed range, radians per second. |
| `MoonLightColor` | Palette\|Moon | (0.0, 0.0, 0.0, 0.0) | Colour of the moonlight (the linked light at night). |
| `MoonLightEnergy` | Palette\|Moon | 0.0 | Energy of the moonlight at full moon, high in the sky (times Light Intensity Scale). |
| `HorizonPeakLuminance` | Palette\|Sky | 0.0 | Luminance of the brightest horizon key (the brightness of the time is 1 there). |

## PDA_AVS_Weather

`/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Weather` — a weather preset (data asset class; the DA_AVS_Weather_* assets)

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `CoverageMin` | Weather\|Sky | 0.0 | Lowest cloud coverage of this weather: the sky draws max(the coverage you pass, this). |
| `WindSpeedScale` | Weather\|Ground | 0.0 | Wind speed multiplier for the rain and snow slant (and for your cloud flow, if you use it). |
| `SkyDarkness` | Weather\|Sky | 0.0 | How far the sky colour moves toward Sky Tint (0 keeps the time's colour). |
| `SkyTint` | Weather\|Sky | (0.0, 0.0, 0.0, 0.0) | Colour the sky moves toward (the time's brightness is kept). |
| `CloudDarkness` | Weather\|Sky | 0.0 | How far the cloud colours move toward Cloud Tint (the steps between them are kept). |
| `CloudTint` | Weather\|Sky | (0.0, 0.0, 0.0, 0.0) | Colour the clouds move toward. |
| `Sunlight` | Weather\|Sky | 0.0 | Sunlight: scales the sun light, the sun disk and glow and the light on the clouds. 0 lets no sun through. |
| `Haze` | Weather\|Sky | 0.0 | How much haze covers the sky near the horizon. 1 covers the lower half of the sky. |
| `HazeColor` | Weather\|Sky | (0.0, 0.0, 0.0, 0.0) | Haze colour at the brightest hour (the time's brightness scales it). |
| `FogDensity` | Weather\|Ground | 0.0 | Ground fog density of this weather, per metre, for the linked fog when Drive Fog is on (the fog's Fog Density gets ten times this, times Weather Fog Scale, on top of Fog Base Density). |
| `RainAmount` | Weather\|Ground | 0.0 | Rain amount, 0 to 1. |
| `SnowAmount` | Weather\|Ground | 0.0 | Snow amount, 0 to 1. |
| `LightningPerMinute` | Weather\|Ground | 0.0 | Lightning flashes per minute. 0 never flashes. |
| `CloudForm` | Weather\|Sky | 0.0 | Shape of the clouds under this weather, 0 to 2: the light inside the clouds is spread over the shadow, mid and light steps, with lit tops and dark hollows, so a thick overcast layer is not one grey. 0 draws the clouds as the other values leave them. |
| `FogFalloffScale` | Weather\|Ground | 0.0 | How much faster the linked fog thins with height under this weather (the fog's Fog Height Falloff is the sky's Fog Height Falloff times this, when Drive Fog is on). Above 1 keeps the weather's fog low: the ground and the far hills are hazed and the clouds above stay clear. 1 changes nothing. |

## PDA_AVS_WeatherCycle

`/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_WeatherCycle` — a weather table (data asset class)

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `SlotSeconds` | Weather Cycle | 0.0 | Length of a slot in real seconds. Each slot picks its weather from the rows' weights. |
| `TransitionSeconds` | Weather Cycle | 0.0 | Seconds at the head of a slot to move from the weather before (at most the slot's length). |
| `Seed` | Weather Cycle | 0 | Seed of the weather order. The same seed and the same time give everyone the same weather. |
| `Entries` | Weather Cycle | [] | The rows (PDA_AVS_WeatherCycleEntry). Each slot picks one by weight. |

## PDA_AVS_WeatherCycleEntry

`/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_WeatherCycleEntry` — a row of a weather table (data asset class)

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `Preset` | Weather Cycle | None | The weather of this row (a PDA_AVS_Weather). Empty is clear (changes nothing). |
| `Weight` | Weather Cycle | 0.0 | How often this row comes, against the other rows' weights. 0 never comes. |
| `CoverageLow` | Weather Cycle | 0.0 | Lowest cloud coverage passed in a slot of this weather (each slot picks between low and high). |
| `CoverageHigh` | Weather Cycle | 0.0 | Highest cloud coverage passed in a slot of this weather. |

## BP_AVS_ExampleSkySync

`/Game/AnimeVolumetricSky/Examples/BP_AVS_ExampleSkySync` — example: the game's side for multiplayer (Multiplayer.md)

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `Rig` | Sky Sync | None | The rig (BP_AVS_SkyRig) kept the same on every machine. Empty: the first rig in the level. |
| `UpdateSeconds` | Sky Sync | 0.05 | How often this actor looks at the rig, in seconds (a timer; it does not tick). |
| `ResyncSeconds` | Sky Sync | 0.05 | A client puts its clock to the server's when they are further apart than this, in seconds. In between its clock runs by itself. |
| `Revision` | Sky Sync\|Replicated | 0 | Counts the server's changes. A client applies the values when it changes (On Rep Revision). |
| `BaseServerSeconds` | Sky Sync\|Replicated | 0.0 | The server's world time (Get Server World Time Seconds) at which the rig's clock had Base Elapsed. |
| `BaseElapsed` | Sky Sync\|Replicated | 0.0 | The rig clock's Elapsed Seconds at Base Server Seconds. |
| `bClockRunning` | Sky Sync\|Replicated | true | The server's rig clock is running. |
| `StartHour` | Sky Sync\|Replicated | 0.0 | The server's rig clock Start Hour. |
| `DayLengthMinutes` | Sky Sync\|Replicated | 24.0 | The server's rig clock Day Length Minutes. |
| `CloudSeed` | Sky Sync\|Replicated | 0 | The server's sky Cloud Seed. |
| `WindDirectionDeg` | Sky Sync\|Replicated | 0.0 | The server's sky Wind Direction Deg. |
| `WindSpeed` | Sky Sync\|Replicated | 0.0 | The server's sky Wind Speed. |
| `MoonPhase` | Sky Sync\|Replicated | 0.5 | The server's sky Moon Phase. |
| `bGameWeather` | Sky Sync\|Replicated | false | The game picked the weather (Change Weather). Off: the rig's weather table, the same on every machine from the clock. |
| `WeatherFrom` | Sky Sync\|Replicated | None | The weather the game's change began from. |
| `WeatherTo` | Sky Sync\|Replicated | None | The weather the game picked. |
| `ChangeStartServerSeconds` | Sky Sync\|Replicated | 0.0 | The server's world time the change began at. |
| `ChangeSeconds` | Sky Sync\|Replicated | 0.0 | Seconds the change takes. |
| `GameCloudCoverage` | Sky Sync\|Replicated | 0.4 | The cloud coverage while the game picks the weather. |

### Functions

| Function | Inputs | Outputs | What it does |
|---|---|---|---|
| `ApplyState` | — | — | Client: sets the rig's clock to the server's start, day length and running, and puts its elapsed seconds back when they drift by more than Resync Seconds (or the server changed something). The clock runs by itself in between. |
| `ChangeWeather` | `NewWeather`, `Seconds` | — | Server: moves every machine's sky from the weather now to New Weather over Seconds (0: at once). The rig's Auto Weather goes off. |
| `FindRig` | — | — | Finds the rig when Rig is empty: the first BP_AVS_SkyRig in the level (every machine finds the same one). |
| `GameBlend` | — | `Blend` | Returns how far the game's weather change is, from the server time (a client that joins half way gets the same). |
| `HasChanged` | — | `bChanged` | Server: whether the rig's clock or the sky's flow values differ from what was published, or nothing was published yet. |
| `OnRep_Revision` | — | — | Client: called when the server changed something (it also runs on the server when it sets Revision). |
| `Publish` | — | — | Server: publishes the rig's clock and sky values (replicated; clients move on from them by themselves). |
| `ServerNow` | — | `Seconds` | Returns the server's world time, the same moment on every machine. Before the game state arrives, this machine's time. |
| `SetCloudCoverage` | `NewCloudCoverage` | — | Server: sets the cloud coverage used while the game picks the weather. |
| `Step` | — | — | Every Update Seconds (a timer, no tick): the server publishes what changed; every machine applies it. |
| `TargetElapsed` | — | `Seconds` | Returns the clock's Elapsed Seconds now: the published value plus the server time since, while it runs. |
| `UseTableWeather` | — | — | Server: gives the weather back to the rig's table (Auto Weather on, from the weather now to the table's). |
| `WeatherNow` | — | `Weather` | Returns the weather asset the sky is closest to now (the one a new change starts from). |

## BP_AVS_DemoLake

`/Game/AnimeVolumetricSky/Demo/BP_AVS_DemoLake` — the demo lake

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `Rig` | Demo\|Links | None | The sky rig (BP_AVS_SkyRig) of the demo. Select it to change the time, the weather and the look in its details panel. |
| `Views` | Demo\|Links | [] | The view cameras the panel's View button goes through at play (wide, cabin, sunset, moon, deck, up). |
| `Palettes` | Demo | ["/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Palette.PDA_AVS_Palette_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Palette_SummerBlue.DA_AVS_Palette_SummerBlue'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Palette.PDA_AVS_Palette_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Palette_Pastel.DA_AVS_Palette_Pastel'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Palette.PDA_AVS_Palette_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Palette_GoldenNostalgia.DA_AVS_Palette_GoldenNostalgia'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Palette.PDA_AVS_Palette_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Palette_Fantasy.DA_AVS_Palette_Fantasy'"] | The palettes the panel's Palette button goes through. |
| `Weathers` | Demo | ["/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Weather.PDA_AVS_Weather_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Weather_Clear.DA_AVS_Weather_Clear'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Weather.PDA_AVS_Weather_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Weather_Cloudy.DA_AVS_Weather_Cloudy'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Weather.PDA_AVS_Weather_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Weather_Rain.DA_AVS_Weather_Rain'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Weather.PDA_AVS_Weather_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Weather_Snow.DA_AVS_Weather_Snow'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Weather.PDA_AVS_Weather_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Weather_Storm.DA_AVS_Weather_Storm'"] | The weathers of the panel's weather buttons. |
| `bShowPanel` | Demo | true | At play, show the control panel (WBP_AVS_DemoPanel). |
| `bShowcaseLook` | Demo | true | At play, start with the showcase look: the post process Showcase Post (bloom, lens flares, Lumen, grading) and the fog and sun values set on the rig in this level. Off: the product as placed. The panel's Showcase button switches it; the editor shows it on. |
| `LampIntensity` | Demo\|Lamp | 7.75 | Intensity of the cabin's light at night (candelas; it lights the rain by the cabin). |
| `LampOnFrom` | Demo\|Lamp | 0.2 | The light is fully on below this time brightness (MPC_AVS TimeBrightness). The cabin's windows glow the same way (M_AVS_DemoCabin). |
| `LampOnTo` | Demo\|Lamp | 0.45 | The light is off above this time brightness. |

### Functions

| Function | Inputs | Outputs | What it does |
|---|---|---|---|
| `ShowPanel` | — | — | At play: shows the control panel (it keeps no values of its own; it switches the rig). |
| `SyncMaterials` | — | — | Internal: copies the rig's sky material values (colour set, quality, cloud layer) to the water and the mountains, which draw with the sky's shader. |
| `SyncToRig` | — | — | Editor button: the water, the mountains and the lamp follow the rig again. |
| `UpdateLamp` | — | — | Internal: turns the lamp on at night, from the brightness of the hour (between Lamp On From and Lamp On To). |

## WBP_AVS_DemoPanel

`/Game/AnimeVolumetricSky/Demo/WBP_AVS_DemoPanel` — the demo's control panel

### Variables

| Variable | Category | Default | Description |
|---|---|---|---|
| `Rig` | Demo Panel\|Links | None | The sky rig the panel switches (set by BP_AVS_DemoLake before it adds the panel). |
| `Views` | Demo Panel\|Links | [] | The view cameras Next View goes through. |
| `Palettes` | Demo Panel\|Links | ["/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Palette.PDA_AVS_Palette_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Palette_SummerBlue.DA_AVS_Palette_SummerBlue'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Palette.PDA_AVS_Palette_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Palette_Pastel.DA_AVS_Palette_Pastel'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Palette.PDA_AVS_Palette_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Palette_GoldenNostalgia.DA_AVS_Palette_GoldenNostalgia'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Palette.PDA_AVS_Palette_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Palette_Fantasy.DA_AVS_Palette_Fantasy'"] | The palettes Next Palette goes through. |
| `Weathers` | Demo Panel\|Links | ["/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Weather.PDA_AVS_Weather_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Weather_Clear.DA_AVS_Weather_Clear'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Weather.PDA_AVS_Weather_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Weather_Cloudy.DA_AVS_Weather_Cloudy'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Weather.PDA_AVS_Weather_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Weather_Rain.DA_AVS_Weather_Rain'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Weather.PDA_AVS_Weather_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Weather_Snow.DA_AVS_Weather_Snow'", "/Game/AnimeVolumetricSky/Blueprints/PDA_AVS_Weather.PDA_AVS_Weather_C'/Game/AnimeVolumetricSky/Data/DA_AVS_Weather_Storm.DA_AVS_Weather_Storm'"] | The weathers of the weather buttons (clear, cloudy, rain, snow, storm). |
| `ChangeSeconds` | Demo Panel | 8.0 | Seconds a weather button takes to move to its weather. |
| `bGameHolds` | Demo Panel | false | Who holds the time and the weather: off, the rig (its clock and weather cycle); on, this panel (as your game would). |
| `bGameClockRunning` | Demo Panel\|Game | true | While the panel holds the time: the hour moves on (at the rig's Day Length Minutes). |
| `GameStartHour` | Demo Panel\|Game | 0.0 | While the panel holds the time: the hour it started from. |
| `GameStartFlow` | Demo Panel\|Game | 0.0 | While the panel holds the time: the Flow Seconds it started from. |
| `GameElapsedSeconds` | Demo Panel\|Game | 0.0 | While the panel holds the time: seconds since then. With the two above, the only state a multiplayer game would pass. |
| `PaletteIndex` | Demo Panel | 0 | The palette shown (index into Palettes). |
| `ViewIndex` | Demo Panel | 0 | The view camera Next View went to last. |
| `StrikeCount` | Demo Panel\|Notices | 0 | On Lightning Struck heard from the rig. |
| `DayCount` | Demo Panel\|Notices | 0 | On Day Changed heard from the rig. |
| `FinishedCount` | Demo Panel\|Notices | 0 | On Change Finished heard from the rig. |
| `LastNotice` | Demo Panel\|Notices |  | The last notice heard. |
| `ShowcasePost` | Demo Panel\|Links | None | The demo's showcase post process (set by BP_AVS_DemoLake). The Showcase button turns it on and off. |
| `bShowcaseLook` | Demo Panel\|Showcase | true | The showcase look is on: the demo's post process (bloom, lens flares, Lumen, grading) and the fog and sun values set on the rig in the level. Off: the product as placed. |
| `bShowcaseApplied` | Demo Panel\|Showcase | true | The rig holds the showcase values now (the level's), not the product's. |
| `SavedFogBaseDensity` | Demo Panel\|Showcase | 0.012 | The showcase value of FogBaseDensity, kept while the look is off. |
| `SavedFogMaxOpacity` | Demo Panel\|Showcase | 0.85 | The showcase value of fog_max_opacity, kept while the look is off. |

### Functions

| Function | Inputs | Outputs | What it does |
|---|---|---|---|
| `Anchor` | — | — | Starts the panel's game time again from the sky's hour and Flow Seconds now, so nothing jumps. |
| `GameHour` | — | `Hour` | Returns the panel's game hour: its start hour plus the time since, at the day length, while its clock runs. |
| `Heard` | `Notice` | — | Keeps and shows a notice the rig sent. |
| `HidePanel` | — | — | Button: hides the panel (a small Show panel button stays). |
| `NextPalette` | — | — | Button: the next colour set (the rig's Set Palette). |
| `NextQuality` | — | — | Button: the next cloud quality (low, medium, high). |
| `NextView` | — | — | Button: looks through the next view camera. |
| `PickWeather` | `Index` | — | Weather button: turns auto weather off and moves to that weather over Change Seconds (the rig's Change Weather). |
| `Refresh` | — | — | Updates the weather, look and notice texts (a timer of 0.25 s, no tick). |
| `SetChangeSeconds` | `NewSeconds` | — | Slider: the seconds a weather button takes. |
| `SetDayLength` | `NewDayLengthMinutes` | — | Slider: the real minutes of one game day. |
| `SetGameHolds` | `bHolds` | — | Sets who holds the time and the weather. The game: the rig's clock and auto weather go off and the panel goes on from the sky's hour and flow now. The rig: both go on again from where the sky is. |
| `SetHour` | `NewHour` | — | Slider: the hour (the panel's start hour, or the rig's Set Time Of Day). |
| `SetLabel` | `Target`, `NewText` | — | Puts a text in a text block. |
| `SetPanelVisible` | `bVisible` | — | Shows the panel, or hides all of it (for pictures). |
| `SetShowcaseLook` | `bOn` | — | Off: keeps the fog and sun values the demo level set on the rig and puts the product's values on. On: puts the demo's values back. |
| `Show` | `Target`, `bVisible` | — | Shows or hides the widget of that name. |
| `StepGame` | — | — | While the panel holds the time (a timer of 0.05 s, no tick): passes the hour and Flow Seconds to the rig, from the start hour, the start flow and the seconds since. |
| `ToggleAutoWeather` | — | — | Button: the rig's auto weather on or off (only while the rig holds the weather). |
| `ToggleClock` | — | — | Button: stops or starts the day (the panel's clock, or the rig's). |
| `ToggleGameHolds` | — | — | Button: switches who holds the time and the weather. |
| `ToggleShowcaseLook` | — | — | Button: the demo's showcase look on or off (what the product gives, and what the demo adds). |
