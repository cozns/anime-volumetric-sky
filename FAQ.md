---
title: "FAQ / Troubleshooting"
nav_order: 10
---

# FAQ / Troubleshooting

## Questions

**Do I need C++, a plugin or project settings?**
No. The product is content only. Copy it into `Content`, place `BP_AVS_SkyRig` and it works with a new project's
default settings ([Quick Start](QuickStart.md), section 1).

**Which actor do I place?**
`BP_AVS_SkyRig` when your level has no lighting yet: it brings its own sun, sky light and fog. `BP_AVS_Sky` (and the
clock, the weather cycle and the rain and snow, if you want them) when you keep your own lights
([Quick Start](QuickStart.md), section 2).

**How do I make it night, or make it rain, in the editor?**
Night: the rig's **Time Of Day** = `0`. Rain: turn **Auto Weather** off, then set **Manual Weather** to
`DA_AVS_Weather_Rain` ([Quick Start](QuickStart.md), section 3).

**Can my game own the time and the weather?**
Yes. Turn the rig's **Clock Running** and **Auto Weather** off and call **Set Time Of Day** and **Change Weather**
([Quick Start](QuickStart.md), section 6).

**Does every player see the same sky?**
Yes, when every machine passes the same values. The sky is not replicated by itself; `Examples/BP_AVS_ExampleSkySync`
shows what to send ([Multiplayer](Multiplayer.md)).

**Can I use it in cutscenes and renders?**
Yes. Key the rig's values in Sequencer and render with Movie Render Queue ([Cinematics](Cinematics.md)).

**Can I make my own colours, weathers and clouds?**
Yes. Duplicate a colour set, a weather preset or the sky material instance and set it on the rig
([Customize the Look](CustomizeLook.md)). Every value is listed in the [Reference](Reference.md).

**How heavy is it?**
About 1 ms of GPU for the clouds at the default quality on an RTX 4060 Ti at 1920 x 1080; lower qualities are lighter
([Performance & Quality](Performance.md)).

**Can I use it with Sky Atmosphere or Volumetric Cloud?**
Not in the same level: remove them first ([Tested Environments & Known Limits](TestedEnvironments.md)).

**Does it run on mobile or VR?**
This version was not tested there ([Tested Environments & Known Limits](TestedEnvironments.md)).

## Something looks wrong

| What you see | Check |
|---|---|
| No sky, or the engine's sky | another sky is still in the level (Sky Atmosphere, Volumetric Cloud, `SM_SkySphere`, `BP_Sky_Sphere`); or the shaders are still compiling (wait) |
| The sky is far off or cut | the sky actor (or the rig) is far from where you look: set its Location near the middle of your level |
| Far mountains fade into the sky | the sky is a sphere of about 10 km around the sky actor (or the rig); things beyond it fade: raise the actor's Scale (2 doubles the sphere; the sky looks the same) |
| Too dark or too bright, the night is light grey | auto exposure: use a manual exposure ([Quick Start](QuickStart.md), section 5) |
| I set Manual Weather and nothing changed | Auto Weather is on: turn it off |
| A value I set in a Child Actor Template goes back | the rig gives that value: set it on the rig ([Quick Start](QuickStart.md), section 3) |
| Things blow out white at night | your Directional Light is not linked to the sky, so it keeps the sun's strength at midnight: link it in **Sky > Links > Sun Light** (or use the rig) |
| A black band below the horizon | your fog has no colour without Sky Atmosphere: turn on the sky's **Drive Fog**, or set the fog's colours yourself |
| The light does not follow the sun | link the Directional Light in **Sky > Links > Sun Light** and set it **Movable** |
| No rain or snow | place `BP_AVS_Precipitation` and set its **Sky** (the rig has its own); the weather must be Rain, Snow or Storm |
| Rain under a roof | keep **Shelter** on in `BP_AVS_Precipitation`; call **Refresh Shelter** after building or breaking a roof |
| Snow never comes | the default weather order has no snow: use **Change Weather** or your own table |
| A yellow warning while lightning flashes | it depends on your lights' **Forward Shading Priority** values ([Tested Environments & Known Limits](TestedEnvironments.md)) |
| The clients' skies differ in multiplayer | see the common mistakes in [Multiplayer](Multiplayer.md), section 5 |

Still stuck? Write to us: [Support](Support.md).
