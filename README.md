# Melancholy Weathers by PIPNIK - Official modpage (SSS24)

![Thumbnail](thumbnail.gif)

[![YouTube](https://img.shields.io/badge/YouTube-@PIPNI__K-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/@PIPNI_K)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support_the_project_-13C3FF?style=flat&logo=ko-fi&logoColor=white)](https://ko-fi.com/pipnik)
![Discord](https://img.shields.io/badge/Discord-%40pipni.k__-5865F2?style=flat&logo=discord&logoColor=white)

## Features
- Over 470 exclusive, handmade skyboxes - rendered using gamedev software (Terragen)
- This addon is fully skyboxed with my own assets, meaning that every single skybox you see in the game has been rendered from an empty scene by myself, and can't be found within any other game or mod(This process took 16 months)
- Over 40 original weather presets, featuring multiple categories
- 5 different events
- 3 natural LUTs to choose from (very basic colorgrading and contrast correction, nothing more is needed)
- Dynamic and emergent weather occurence system
- Dynamic event behavior system
- Dynamic rain sound effects


*Below you can find the standard installation guide, the Non-SSS installation guide can be found in the Troubleshooting section*

# Standard installation guide 
## [Alternative video installation guide by Venoxium](https://youtu.be/kohYAPm2U0g)

- *Melancholy Weathers is a standalone weather addon, meaning it's not compatible with any other weather addons, like for example Atmospherics*
- *DX11 is the only officially supported platform (it doesn't mean that the addon won't work on DX8 if you know what you're doing)*
- *Melancholy will work on any modpack that's made ontop of Anomaly (for example Gamma), but I won't be providing individual install guides for every single modpack in existence, only general instructions, aswell as the incompatibilies*

## Requirements
- [Enhanced Shaders and Color Grading by KennShade](https://www.moddb.com/mods/stalker-anomaly/addons/enhanced-shaders-and-color-grading-for-151)
- [Beef's Shader Based NVGs by theRealBeef](https://www.moddb.com/mods/stalker-anomaly/addons/beefs-shader-based-nvgs-v10)
- [Screen Space Shaders by Ascii1457](https://www.moddb.com/mods/stalker-anomaly/addons/screen-space-shaders) *[Please refer to the install instructions on the SSS modpage for the initial install, then check your modules against my install guide]*
- [Dark Signal Soundscape Overhaul ***[Melancholy Edition]*** by Shrike](https://www.moddb.com/mods/stalker-anomaly/addons/dark-signal-soundscape-overhaul-melancholy-edition) (don't tick `no spoops`)

## Melancholy Weathers is NOT compatible with:
- NPCs Die in Emissions for Real
- MSIG (Oleh's Miscellaneous Sound Improvements)
- Any other weather addons 
- Persistent weather and W.P.W.M. (Melancholy ships it's own persistence system)
- Sound overhaul addons other than [Dark Signal Soundscape Overhaul ***[Melancholy Edition]***](https://www.moddb.com/mods/stalker-anomaly/addons/dark-signal-soundscape-overhaul-melancholy-edition) (Addons that don't overwrite or replace any sound effects and simply add more are fine)
- New levels
- Sleep timelapse
- Use custom engine forks at your own risk, I can't guarantee compatibility with every single fork out there

## Preparations
1. Make sure that you don't have any incompatible addons currently enabled in your modlist
2. ES/SSS/BEEFS Shouldn't be at the bottom of your modlist, keep them in their original place, if you're installing on a fresh copy of Vanilla Anomaly - I'm assuming that you know what you're doing

## Notice for Gamma users:

### ***Gamma users need to update Gamma to the latest hotfix as in [December 16th 2026] (if you updated/installed gamma on the 16th you're fine, if before that then update. After doing so disable the following addons in your modlist:***

- Atmospherics
- NPCs Die in Emissions for Real
- MSIG - Oleh's Miscellaneous Sound Improvements ***(but keep Oleh's Sounds MCM Menu and Utilities enabled)***

### ***Then proceed with the installation guide below***

## [Download latest version](https://github.com/PIPNIK-uhhhh/Melancholy-Weathers/releases)

## Installation

1. Reinstall `Enhanced Shaders`, ticking ONLY these modules:
  - 01 Enhanced Shaders - PBR
  - Optional - Corrected Cubemaps
  - Optional - Fixed Bloom
2. Reinstall `Beef's NVGs`, ticking ONLY these modules:
  - Beef's NVGs
  - Beef's NVGs - Patch (Only ES No SSR)
3. Reinstall `Screen Space Shaders`, ticking ONLY these modules: *[Please refer to the install instructions on the SSS modpage for the initial install, then check your modules against my install guide]*
  - 00 - MAIN FILE
  - 00 - MAIN FILE (MV)
  - 00 - PATCH - [ Beefs NVGs ]
  - 00 - PATCH - [ Enhanced Shaders 1.10 ]
  - 01 - AO
  - 02 - SSS
  - 03 - SSR
  - 04 - SSR WATER
  - 05 - Rain
  - 05 - Rain - Footsteps
  - 05 - Rain - HUD Raindrops
  - 05 - Rain - Puddles
  - 06 - Weapons DOF
  - 07 - Indirect Light
  - 08 - New Shadows & Light Features
  - 09 - Interactive Grass
  - 10 - Wind
  - 11 - Terrain Upgrade
  - 12 - Upscalers (DLSS & FSR)
  - 50 - PostProcess - LUT
  - 51 - PostProcess - BLOOM
  - 52 - PostProcess - Motion Blur
  - 53 - PostProcess - TAA 
  - 90 - SKY DEBANDING
  - 91 - FLORA FIXES & IMPROVEMENTS
  - 92 - FOG
  - 93 - BLOOD DECALS
  - 94 - IMPROVED GLOSS & WET SURFACES
  - 95 - PARALLAX
  - 96 - GLASS
  - The extras depend on the rest of your setup, choose accordingly
  - Grass instancing depends on the rest of your setup and your exes, choose accordingly
  - I strongly recommend using upscaling over TAA, but it's up to you and your system
4. Head into `ANOMALY\appdata\` and delete the `shaders-cache` folder
5. Download and install [Dark Signal Soundscape Overhaul ***[Melancholy Edition]***](https://www.moddb.com/mods/stalker-anomaly/addons/dark-signal-soundscape-overhaul-melancholy-edition) using MO2 (don't tick `no spoops`)
6. Download and install [Melancholy Weathers](https://github.com/PIPNIK-uhhhh/Melancholy-Weathers/releases) using MO2 (read fomod instructions carefully)
7. Launch the game, head into `Mod Configuration Menu`, then into the `SSS` tab, and on ALL tabs press the `default` button, then press `apply`*(Upscaler and TAA tabs are up to your own preference)*
8. Go to `main menu -> settings -> visual -> weather` -> make sure that weather persistence is disabled (Melancholy ships its own persistence module)
9. Open the game console by pressing the tilda key, (~) → type `cfg_load melancholy` and press enter

## Load order example
*Why does Melancholy have to be on the bottom of my modlist? For example Atmospherics in Gamma sits right below SSS?*
`- Melancholy isn't Atmospherics, it ships weather occurence aswell as event occurence scripting and sound effects,
if you want your Melancholy to work properly, place it at the bottom of your modlist, as per the install guide`

```
Somewhere in your modlist:
- ES
- BEEFS
- SSS
At the bottom of your modlist:
- Dark_Signal_Soundscape_Overhaul_Melancholy
- Melancholy Weathers
```

# FAQ / Customization / Troubleshooting

## FAQ

1. Do I have to re-apply `cfg_load melancholy` for every single game launch?
`- No, you don't, once you load it once it stays loaded, although you will have to re-apply it if you update or remove Melancholy`

2. Can I change any settings/configs/sss settings?
`- Yes, feel free to do so, but only after you've loaded the baseline configs (Defaulting all tabs in MCM SSS + cfg_load melancholy), for your first playthrough I recommend sticking with my configs though, as they're tuned for the inteneded experience`

3. The rain sounds are too loud, what can I do?
`- Head into MCM -> Melancholy, and tune them to your liking`

4. Can I use external LUTs with Melancholy?
`- Yes, although It's not recommended as the high majority of available LUTs are being developed on and for Atmospherics - making them look bad/off when using Melancholy`

## Customization

1. My game is too dark / too bright, what can I do to fix it?
`- The "r2_tonemap_lowlum" console command acts as a brightness slider for this addon, try it out - if for whatever reason that isn't enough, here's a list of console commands for adjusting brightness:`

```
r__gamma 
r__exposure 
r2_sun_lumscale 
r2_sun_lumscale_hemi 
r2_sun_lumscale_amb
r2_tonemap 
r2_tonemap_lowlum 
r2_tonemap_adaptation 
r2_tonemap_amount
r2_tonemap_middlegray
ssfx_hud_hemi <- hands/weapon brightness
```

2. How can I customize the weather occurence settings / weights?
```
1. Inside Melancholy directory go to /configs/environment/
2. Open dynamic_weather_graphs.ltx in a text editor
3. Occurence weights start at line 116, bigger number = bigger chance to occur
4. Make your changes and save the file
```
3. How can I make my own LUT for Melancholy?
- https://www.youtube.com/watch?v=avjcAQjsBuM

## Troubleshooting

1. I'm crashing with `aaaa_script_fixes_mp.script`
- First of all, make sure that weather persistence within `main menu -> settings -> visual -> weather` is DISABLED, then download the optional patch and install it below Melancholy, alternatively you can also try creating a new save

2. I used weather editor without actually knowing how to do that, and now my game is broken - help!
- Open weather editor and press the play button, then make a save and exit the game, delete shaders-cache in ANOMALY/appdata, load back into the save you made and sleep for 25 ingame hours

3. Can I use Melancholy without SSS?
- Yes, all you need to do is:
1. Reinstall `Melancholy` and choose all `Non-SSS` options in fomod (partial compatibility)
2. Reinstall `Beef's NVG` to include ONLY: `Beefs NVG and Beefs NVG ES no SSR modules`
3. Reinstall `Enhanced Shaders` to include ONLY: `No PBR, Fixed Bloom and Corrected Cubemaps`
5. Delete shaders-cache in `ANOMALY/appdata`
6. Input `cfg_load melancholy` into the console (~)

# Credits

*Melancholy has received many contributions over the long ass period of its development, I am equally thankfull to everybody who decided to help me, either by testing, giving feedback or contributing code*

## Special thanks:

- Every single person out of the 900 people who decided to support my project in its early acess phase
- Sickhowl - contributing a huge amout of LUA code for custom scripting 
- Shrike - DSSO, basically the entirety of sound design for Melancholy
- Erandis - feedback, playtesting, Variable Rain SFX
- UmYeahNo - initial inspiration for the dynamic weather system, help with scripting
- KhaosInc - author of the dynamic event system, help with scripting
- Huh? - modding feedback and knowledge
- BloodOfSniper - making custom modding tools for my request
- LVutner & Hippobot - feedback and shader knowledge
- Oflin - playtesting, feedback
- Priler - help with scripting
- Babaegg - feedback
- Frosdan - feedback
- SoundTrackJ - feedback
- bungling cus hes cool
- Ascii1457 - help with scripting, Screen Space Shaders

# Use of AI
- All use of AI is disclosed in each relevant file as a comment(check gamedata/scripts)
- Generative LLMs were not used at any point for creation of texture/visual assets

# Melancholy Weathers – Copyright and license

**Project:** Melancholy Weathers  
**Author:** PIPNIK  
**Copyright:** © 2026 PIPNIK and respective contributors  
**Project licensing overview:** Version 1.0

## 1. Overview

Melancholy Weathers includes original and third-party contributions. The licensing arrangement for project files depends on their location in the directories listed below. Third-party material remains subject to the rights of its respective copyright holder.

## 2. All Rights Reserved (ARR)

The following directories and their contents are designated as All Rights Reserved:

- gamedata/configs/environment/weathers/
- gamedata/configs/environment/weather_effects/
- gamedata/textures/sky/
- gamedata/textures/shaders/

No permission is granted for any use of these materials, including personal use, without explicit prior written permission from the applicable copyright holder. See LICENSE-ARR.md.

## 3. PolyForm Noncommercial License 1.0.0

This project designates the following directories for the official PolyForm Noncommercial License 1.0.0:

- gamedata/scripts/
- gamedata/shaders/r3/
- gamedata/sounds/
- gamedata/textures/anamflares/
- gamedata/textures/fx/
- gamedata/textures/lights/

The official license text is included unchanged in LICENSE-POLYFORM-NC.md. The license grants rights only over rights the licensor can license; third-party contributions may have separate rights and restrictions.

### Official PolyForm conditions

Under the official license, anyone distributing a copy of licensed software must provide recipients either the license terms or their URL, together with copies of the licensor-provided plain-text lines beginning exactly with Required Notice:. See NOTICE.md.

The official license does not impose a GPL-like share-alike condition or require visible credit in a mod description.

### Project attribution and credit request

PIPNIK asks people reusing Melancholy Weathers to credit the project and the original creators of reused third-party material, preferably in the receiving project's description or README, and to link to the project credit page:

https://github.com/PIPNIK-uhhhh/Melancholy-Weathers-by-PIPNIK

This is a separate project attribution request, not a condition imposed by PolyForm. The official license's notice conditions are the ones described above.

## 4. Monetized Content Creation

PIPNIK permits monetized videos, gameplay recordings, livestreams, reviews, showcases, and other ordinary content creation featuring Melancholy Weathers, only to the extent PIPNIK is authorized to license the rights involved. This permission does not authorize commercial sale or redistribution of the underlying files and does not override third-party rights.

## 5. License Scope

The licensing arrangements described here apply to the explicitly listed directories and their contents. Files outside those directories are not automatically covered by either arrangement. Any separate rights or restrictions held by third parties must be respected.

PolyForm Noncommercial 1.0.0 is written in terms of “software.” Applying it to non-code materials such as textures and sounds is a scope caveat that may raise interpretation questions. This caveat does not claim that the license is invalid or change the directory assignment stated above.

## 6. Versioning

The initial project licensing release is dated 2026 and uses:

- All Rights Reserved notice: Version 1.0
- PolyForm Noncommercial: Version 1.0.0 (official license version)

Future project licensing changes will be documented separately. The official PolyForm license text will not be modified.

## 7. Contact

For licensing questions or permission requests concerning ARR-protected materials, contact PIPNIK through the official project page:

https://github.com/PIPNIK-uhhhh/Melancholy-Weathers-by-PIPNIK

---

Melancholy Weathers  
Copyright © 2026 PIPNIK and respective contributors.
