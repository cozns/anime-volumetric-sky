---
title: "Home"
nav_order: 1
---

# Anime Volumetric Sky

Anime Volumetric Sky is a sky for Unreal Engine 5.8: a sky colour that follows the time of day, volumetric clouds with
stepped light that you can fly the camera under, a moon and stars, weather (clear, cloudy, rain, snow, storm) with rain
and snow, and four colour sets. It is content only: no C++, no plugins and no project settings to change.

New here? Start with [Quick Start](QuickStart.md): from an empty level to a working sky in a few steps.

## Pages

| Page | What it is for |
|---|---|
| [Quick Start](QuickStart.md) | put the sky in a level, change the time and the weather in the editor, set the exposure, let your game move the time and the weather |
| [Example Levels](ExampleLevels.md) | the levels and example actors that come with the product, and what to try in each |
| [Customize the Look](CustomizeLook.md) | three worked examples: a colour set, a weather, the clouds' shape and light |
| [Multiplayer](Multiplayer.md) | every player sees the same sky: what to send, and an example actor that sends it |
| [Cinematics](Cinematics.md) | key the sky in Sequencer and render it with Movie Render Queue |
| [Reference](Reference.md) | every variable, event and function, with its tooltip |
| [Performance & Quality](Performance.md) | the cloud quality levels and what they cost on the GPU |
| [Tested Environments & Known Limits](TestedEnvironments.md) | what this version was checked with, and what it does not do |
| [FAQ / Troubleshooting](FAQ.md) | common questions and what to check when something looks wrong |
| [Changelog](Changelog.md) | what changed in each version |
| [Support](Support.md) | how to contact us |

## At a glance

| | |
|---|---|
| Engine | Unreal Engine 5.8 (Windows, DirectX 12) |
| Product folder | `Content/AnimeVolumetricSky` |
| Place in a level | `Blueprints/BP_AVS_SkyRig` (one actor with its own sun, sky light and fog), or `BP_AVS_Sky` and the parts with your own lights |
| Levels | `Maps/L_AVS_Tutorial` (numbered signs to try the steps), `Maps/L_AVS_Demo` (a lake with a control panel) |
| Multiplayer | the sky draws from the values it is given; nothing is replicated by itself ([Multiplayer](Multiplayer.md)) |
| Questions | [Support](Support.md) |
