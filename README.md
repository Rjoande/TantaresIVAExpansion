![Tantares IVA Expansion](https://rjoande.github.io/headers/tantares-iva.jpg)

[![CKAN](https://img.shields.io/badge/CKAN-indexed-3fa34d?labelColor=1b2130)](https://github.com/KSP-CKAN/CKAN-meta/tree/master/TantaresIVAExpansion)
[![Version](https://img.shields.io/github/v/release/Rjoande/TantaresIVAExpansion?include_prereleases&label=version&labelColor=1b2130&color=f2a541)](https://github.com/Rjoande/TantaresIVAExpansion/releases)

A small expansion mod for Kerbal Space Program 1.12.x that adds realistic internal views (IVA) to the Soyuz, Progress, and some Mir/ISS modules from the popular [Tantares](https://github.com/Tantares/Tantares) mod.

After years without any custom IVAs for Tantares, I decided to create and share my own.

## Features

- Realistic, Reviva-switchable IVAs for Soyuz (T/TM, MS)
- IVA for Soyuz LOK (Virgo)
- Station module IVAs loosely inspired by real interiors
- Working controls powered by MAS
- Compatible with FreeIVA

## Supported parts

See the full list in the forum thread or in `GameData/TantaresIVAExpansion/patches/TantaresIVAs.cfg`.

## Requirements

**Required:**
- [Tantares](https://github.com/Tantares/Tantares/releases)
- [ASET Props](https://github.com/StoneBlue/ASET-Consolidated-Avionics/releases)
- [MOARdV Avionics System](https://github.com/FirstPersonKSP/AvionicsSystems/releases)
- [Free IVA](https://github.com/FirstPersonKSP/FreeIva/releases)
- [RevIVA](https://github.com/FirstPersonKSP/reviva/releases)
- [B9 Part Switch](https://github.com/blowfishpro/B9PartSwitch/releases)
- [Module Manager](https://github.com/sarbian/ModuleManager/releases)

**Optional:**
- [MechJeb 2](https://github.com/MuMech/MechJeb2/releases) (for the autopilot buttons on the consoles)
- [HullcamVDS Continued](https://github.com/linuxgurugamer/HullcamVDSContinued/releases) (docking camera on the Tantares docking ports)

**Optional (for Mir/ROS modules):**
- [HabTech2](https://github.com/benjee10/HabTech2/releases)
- [Station Parts Expansion Redux (just the IVAs are needed)](https://github.com/post-kerbin-mining-corporation/StationPartsExpansionRedux/releases)

## Installation

1. Install all required dependencies.
2. Extract the `TantaresIVAExpansion` folder into your `GameData`.

## Known Issues

- ~~In FreeIVA mode, Kerbals may clip through some walls when floating.~~ [Fixed thanks to **Etma**].
- ~~Some hatches may not work properly.~~ [Fixed: the v2 parachute container between capsule and orbital module is now passable in FreeIVA].

## Sending logs and screenshots

If a bug is hard to describe, files help more than words. Zip them and upload
the archive here — no account needed:

**https://www.dropbox.com/request/3yix5g4b6kxagxwebn10**

Name the zip `TantaresIVAExpansion_<issue number or forum nick>.zip` (for example
`TantaresIVAExpansion_issue12.zip`) and mention it in your issue or forum post.

Useful files, in order of importance:

- screenshots of the IVA (F1, saved in `Screenshots/`);
- `KSP.log`, in the KSP folder;
- `Player.log`:
  - Windows: `%USERPROFILE%\AppData\LocalLow\Squad\Kerbal Space Program\Player.log`
  - Linux: `~/.config/unity3d/Squad/Kerbal Space Program/Player.log`
  - macOS: `~/Library/Logs/Unity/Player.log`
- `GameData/ModuleManager.ConfigCache`, when an IVA is missing or a part shows the wrong one;
- the `.craft` file (`saves/<name>/Ships/VAB/`), if the bug depends on a specific vessel:
  it records which IVA is selected in each part.

Please reproduce the problem in a fresh game session first, then quit KSP
before zipping, so the logs are complete.

**Privacy.** Logs contain the paths of your KSP install, which on Windows
usually include your user name. Edit them out if you prefer; it does not
affect the diagnosis. Dropbox asks for a name and an email before uploading:
a nickname is fine. Files are deleted once the issue is closed.

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), with these exceptions:

| Material | License | Author |
|---|---|---|
| Everything not listed below | CC BY-NC-SA 4.0 | Rjoande |
| `props/TIE_ASET/`, adapted from ASET Props | CC BY-NC-SA 4.0 (original: 3.0) | Alexustas, Rjoande |
| `props/TIE_MAS/`, adapted from MOARdV Avionics Systems | CC BY-SA 4.0 | MOARdV, Rjoande |
| `props/TIE_Voltmeter/voltmeter.dds`, repainted stock texture | Not covered | Owners of KSP, Rjoande |

Folders are inside `GameData/TantaresIVAExpansion/`; full texts and credits are in its `LICENSE.txt` and `NOTICE.txt`.
Versions up to 1.0.1 keep the license they were released with.

This mod references, without including them, models and props from Tantares (Beale), ASET Props (Alexustas),
MAS (MOARdV), FreeIVA, HabTech2 (Benjee10) and Station Parts Expansion Redux (Nertea):
all rights belong to their respective authors.

Kerbal Space Program, the Kerbals and all related characters, names, marks
and settings belong to their respective owners. They appear here as fan
content and are not covered by this license. This project is not affiliated
with or endorsed by the owners of Kerbal Space Program.
