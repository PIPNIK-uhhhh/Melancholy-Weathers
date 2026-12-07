# Melancholy Weathers by PIPNIK - Installation/Resources
*This is the standard installation guide, the Non-SSS installation guide can be found in the Troubleshooting section below*
## Requirements
- [Enhanced Shaders and Color Grading by KennShade](https://www.moddb.com/mods/stalker-anomaly/addons/enhanced-shaders-and-color-grading-for-151)
- [Beef's Shader Based NVGs by theRealBeef](https://www.moddb.com/mods/stalker-anomaly/addons/beefs-shader-based-nvgs-v10)
- [Screen Space Shaders by Ascii1457](https://www.moddb.com/mods/stalker-anomaly/addons/screen-space-shaders)
- [Dark Signal Soundscape Overhaul by Shrike](https://www.moddb.com/mods/stalker-anomaly/addons/dark-signal-soundscape-overhaul-melancholy-edition)

## Compatibility
Incompatible with:
- Any other weather addons (Atmospherics, Project Inverno, Mitchikos Weathers, ETC...)
- Weather persistence addons
- Sound addons other than DSSO
- New levels
- Use custom engine forks at your own risk, I can't guarantee compatibility with every single fork out there

## Preparations
1. Make sure that you don't have any incompatible addons currently enabled in your modlist
2. Make sure that all required addons are installed and enabled, if you're playing Gamma you only need to install DSSO
3. ES/SSS/BEEFS Shouldn't be at the bottom of your modlist, keep them in their original place, if you're installing on a fresh copy of Vanilla Anomaly - I'm assuming that you know what you're doing

## Installation
1. Reinstall `Enhanced Shaders`, ticking ONLY these modules:
  - 01 Enhanced Shaders - PBR
  - Optional - Corrected Cubemaps
  - Optional - Fixed Bloom
2. Reinstall `Beef's NVGs`, ticking ONLY these modules:
  - Beef's NVGs
  - Beef's NVGs - Patch (Only ES No SSR)
3. Reinstall `Screen Space Shaders`, ticking ONLY these modules: (skip if installing on gamma)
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
  - The extras depend on the rest of your install, for Gamma tick 990 and 992
4. Head into `ANOMALY\appdata\` and delete the `shaders-cache` folder
5. Download and install DSSO using MO2 (Don't tick no spoops)
6. Download and install Melancholy Weathers using MO2 (read fomod instructions carefully)
7. Launch the game, head into `Mod Configuration Menu`, then into the `SSS` tab, and on ALL tabs press the `default` button, then press `apply`
8. Go to `main menu -> settings -> visual -> weather` -> make sure that weather persistence is disabled (Melancholy ships its own persistence module)
9. Open the game console by pressing the tilda key, (~) → type `cfg_load melancholy` and press enter

## Load order example

```
Somewhere in your modlist:
- ES
- BEEFS
- SSS
At the bottom of your modlist:
- DSSO
- Melancholy Weathers
```

# FAQ / Customization / Troubleshooting

## FAQ

1. Do I have to re-apply `cfg_load melancholy` for every single game launch?
`- No, you don't, once you load it once it stays loaded, although you will have to re-apply it if you're updating Melancholy`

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
1. Reinstall `Beef's NVG` to include ONLY: `Beefs NVG and Beefs NVG ES no SSR modules`
2. Reinstall `Enhanced Shaders` to include ONLY: `No PBR, Fixed Bloom and Corrected Cubemaps`
3. Reinstall Melancholy, choosing the `partial compatibility` module
4. Delete shaders-cache in `ANOMALY/appdata`
5. Skip SSS MCM configs, because obiously you don't have SSS
6. Input `cfg_load melancholy` into the console (~)
