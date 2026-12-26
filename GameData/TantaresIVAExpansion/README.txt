TANTARES IVA EXPANSION
======================

Realistic internal views (IVA) for the Soyuz, Progress and some Mir/ISS modules
of the Tantares mod, for Kerbal Space Program 1.12.x.

- Reviva-switchable IVAs for Soyuz (T, TM, TMA, M, MS)
- IVA for Soyuz LOK (Virgo)
- Station module IVAs loosely inspired by real interiors
- Working controls powered by MAS, FreeIVA compatible
- The original Tantares IVAs stay available in the IVA switch (default)

REQUIREMENTS
------------
Tantares, ASET Props, MOARdV Avionics Systems, FreeIVA,
Reviva, B9 Part Switch, Module Manager.

Optional: MechJeb 2 (for the autopilot buttons on the consoles),
HullcamVDS Continued (docking camera on the Tantares docking ports).

Optional (Mir/ROS modules): HabTech2, Station Parts Expansion Redux (IVAs only).

INSTALLATION
------------
Copy the TantaresIVAExpansion folder into your GameData folder.
When updating by hand, delete the old TantaresIVAExpansion folder first.

LINKS
-----
Source:  https://github.com/Rjoande/TantaresIVAExpansion
Forum:   https://forum.kerbalspaceprogram.com/topic/228073-112x-tantares-iva-expansion-new-internals-for-soyuz-progress-and-miriss/

SENDING LOGS AND SCREENSHOTS
----------------------------
If a bug is hard to describe, files help more than words. Zip them and
upload the archive here (no account needed):

  https://www.dropbox.com/request/3yix5g4b6kxagxwebn10

Name the zip TantaresIVAExpansion_<issue number or forum nick>.zip (for
example TantaresIVAExpansion_issue12.zip) and mention it in your issue or
forum post.

Useful files, in order of importance:
- screenshots of the IVA (F1, saved in Screenshots/);
- KSP.log, in the KSP folder;
- Player.log:
    Windows: %USERPROFILE%\AppData\LocalLow\Squad\Kerbal Space Program\Player.log
    Linux:   ~/.config/unity3d/Squad/Kerbal Space Program/Player.log
    macOS:   ~/Library/Logs/Unity/Player.log
- GameData/ModuleManager.ConfigCache, when an IVA is missing or a part
  shows the wrong one;
- the .craft file (saves/<name>/Ships/VAB/), if the bug depends on a
  specific vessel: it records which IVA is selected in each part.

Reproduce the problem in a fresh game session first, then quit KSP before
zipping, so the logs are complete.

Privacy: logs contain the paths of your KSP install, which on Windows
usually include your user name. Edit them out if you prefer; it does not
affect the diagnosis. Dropbox asks for a name and an email before
uploading: a nickname is fine. Files are deleted once the issue is closed.

LICENSE
-------
CC BY-NC-SA 4.0 (full text in LICENSE.txt), except:
- props/TIE_MAS, adapted from MOARdV Avionics Systems by MOARdV:
  CC BY-SA 4.0 (see the LICENSE.txt in that folder);
- props/TIE_Voltmeter/voltmeter.dds, a repainted stock texture: not covered
  (see the NOTICE.txt in that folder).
The props in props/TIE_ASET are adapted from ASET Props by Alexustas.
Other credits are in NOTICE.txt.

Models and props of Tantares (Beale), ASET Props (Alexustas), MAS (MOARdV),
FreeIVA, HabTech2 (Benjee10) and Station Parts Expansion Redux (Nertea)
are referenced, not included: all rights belong to their authors.

Kerbal Space Program, the Kerbals and all related characters, names, marks
and settings belong to their respective owners. They appear here as fan
content and are not covered by this license. This project is not affiliated
with or endorsed by the owners of Kerbal Space Program.
