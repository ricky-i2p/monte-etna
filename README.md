# Monte Etna (alpha)

A custom Call of Duty: Black Ops III zombies map created for the Jason Blundell & NoahJ456 Mapping Contest.

## Overview

This repository contains the open-source source files and asset links for Monte Etna (WIP ALPHA), a custom Call of Duty: Black Ops III zombies map. These files are required to load the map into the Black Ops III Mod Tools.

**Purpose**: This project is intended for those wishing to load the map in the Black Ops III Mod Tools for study or modification.

**Workshop Version**: [Download WIP ALPHA](https://github.com/ricky-i2p/monte-etna/releases/download/alpha/workshop.zip) | [Steam Community Page](https://steamcommunity.com/sharedfiles/filedetails/?id=3721966940)

## Requirements

Before attempting to install this map, ensure you have the following:

- Call of Duty: Black Ops III (Installed via Steam)

- Black Ops III Mod Tools (Installed via Steam)

- Additional DLC Assets (Installed via Mod Tools)

- All dependencies listed in `REQUIREMENTS.md` (Installed via external links)

## Installation & Setup

### 1. System Requirements
Before installing the map files, ensure your system has the necessary redistributables installed. If you already have them, you may skip this step.

- **Visual C++ Redistributable 2013**: [Download x64](https://download.microsoft.com/download/2/e/6/2e61cfa4-993b-4dd4-91da-3737cd5cd6e3/vcredist_x64.exe)

- **Visual C++ Redistributable 2015**: [Download x64](https://download.microsoft.com/download/9/3/f/93fcf1e7-e6a4-478b-96e7-d4b285925b00/vc_redist.x64.exe)

### 2. File Placement

   **Step A**: Bulk Installation
   - Extract the project source files and move everything to the root folder of the Black Ops III Mod Tools.
   - Move the contents of the external assets from `REQUIREMENTS.md` to the root folder and the `usermaps/zm_volcano_ou` folder respectively.

     > **Note**: Since these assets are not pre-structured in folders within the downloads, you must move the files individually to their respective destinations. It is advised to follow each individual asset's specific instructions if provided.

     > **Important**: Do not move the `"Pack a Punch"` folder from the Chaos Models directory; only move the `"Perks"` folder.
   
   **Step B**: Manual File Placement
   - **WaW HUD**: Copy `libtiff64r.dll` from the `"L3akMod"` folder into the `/bin` folder (It is recommended to back up the original `libtiff64r.dll` first).

   - **Custom Perks**: Place `customperksfactory.luac` into the `usermaps/zm_volcano_ou/ui/uieditor/widgets/HUD/` folder.

### 3. **Sound & Alias Configuration**

   To ensure weapon and teleporter sounds function correctly, you must manually edit the `share/raw/sound/aliases/user_aliases.csv` file:

   - **Teleporter**: Open the `Instructions.txt` file in the `"NSZ_Kino_Teleporter_v0.0.4"` folder and append the "NSZ Common Sounds" section.

   - **Flamethrower**: Open the `Readme.txt` file in the `"ZeRoY flamethrower"` folder and append the "Flamethrower" section.
   - **WaW Weapons**: Open the `ADD TO USER_ALIASES.txt` file in the `"Skye's WaW Pack"` folder and append all text to the bottom.


### 4. **System & GDT Modifications**

   **Ammo Adjustments**: Navigate to `/source_data` and perform the following edits:

   - `skye_t4_colt_m1911.gdt`: Line *30899* → Change `startAmmo` from `5` to `4`.

   - `skye_t4_fg42.gdt`: Lines *32615* and *33905* → Change `maxAmmo` from `9` to `6`.

### 5. **Compiling**

   - Open the Black Ops III Mod Tools Launcher.

   - Wait for the `gdtDB` database to update successfully.
   - Open `zm_volcano_ou` in Radiant (save if prompted).
   - Perform a Full Compile, Bake Lights, and Link.
   - Run the map.

## Credits & Attributions

### Core Development

- **Mapping & Scripting**: Ricky ([Eepsite](http://fimztf32o5uhzun5ihjeqg2uyqd7o55qbu5oq3b5oyxfzi3py75q.b32.i2p), [Onion](http://icomll4qghr66chpjps33hulawban5n7c7b4mmsz52stbscya7nhjoid.onion))

### Assets & Tools

- **Base Assets**: Treyarch ([Black Ops III](https://store.steampowered.com/app/311210/Call_of_Duty_Black_Ops_III))

- **Weapons**: Skye ([WaW Weapons](https://www.icloud.com/iclouddrive/0ae4cDnKzb-OWkdDtpv6UBogg#Skye's_WaW_Pack)), Zeroy ([M2 Flamethrower](https://drive.google.com/file/d/1k4FVM1TKrOxHhzy53g34k7Hc4W8Jxm6X/view?usp=sharing)), Lamy619 ([Bouncing Betty](https://drive.google.com/file/d/1WKvUmQRSAv7EbzYiWOmZAm_Ng_4ZhANZ/view?usp=sharing)), HarryBo21 ([Blundergat/Magmagat](https://mega.nz/file/fH43hAxb#PT1Kr8YnRERlVUPNzraTkln_DYJQ9MBWUIphrNBfVSA))
- **Mechanics**: Vertasea ([Mystery Box](https://mega.nz/folder/3AUWUDqJ#mm2_zMGU5Jt_gc4R_VOwZg)), NateSmithZombies ([Kino Teleporter](https://drive.google.com/file/d/0B7UgA9g1NMfMQ2lDUlFqQldJdEU/view?resourcekey=0-d8wQIjNGa2uZlwVwqvx3iA))
- **Visuals**: KingSlayerKyle ([WaW HUD](https://drive.google.com/file/d/1TwEbNNcF1H59AsKANSvK-MC_09aAbouk/view?usp=sharing)), LG-RZ ([BO3 Shaders](https://github.com/LG-RZ/BlackOps3Shaders/releases/download/v2.2.1/BlackOps3Shaders-v2.2.1.zip)), Pmr360 ([Revive Animation](https://mega.nz/file/s7AnxCgC#XC80rBtWa2YyIpDp49rs_sUfW6XgcgivU9sd412XdOc)) , DTZxPorter ([Custom Perks Factory](https://mega.nz/file/5YpCCI7J#kn4v1wHjuqALjzPQz652xKvDeW4bji3cm_hE5GZKPbE)), D3V Team ([Lua/L3akMod](https://mega.nz/file/cVpmDBZA#9frRl0NLk6hg7PA0tvBm6MItZeRSN_DDyrtht_fghUs)), HarryBo21 ([BO3 FX Library](https://mega.nz/file/6WYARBxB#-NUWhmjzCySBXx9FCBpTy_wvjhe5FsyBec7nPKYwOl0))
- **Perks**: MikeyRay ([PHD Flopper](https://mega.nz/file/pQslUQ7D#P7xuWU3zEwwWQyT_eHSPc_iY_DLjl_ciBFphen1zS3o)), PeperGogo ([Chaos Odin](https://mega.nz/file/lVp1AaSQ#gmafI31VlGyvojwFfhmpOSId-ejVuO1YYocnDFMPxss)), eMox (~~[Aether Perk Machines](https://mega.nz/file/w0xwQTBS#uJKjCPKNPhjJyyaq3B8R9qZMfHhksie4p3I0AsQBtMM)~~)
- **Audio**: Shidouri ([Classic Round Sounds](https://mega.nz/file/4rYFwAYD#NONKAj9s1NcxVS_AAnUazXmPS1GLVImf7KudTi5Oo_g)), ItsZecstasy ([Kino Character Vox](https://drive.google.com/drive/folders/1HTAfTBGEpJqPluR9w0nqmon7ukLQlzB8?usp=sharing)) 

### Special Thanks

Thanks to the community tutorials provided by:
- [ItsBrodes](https://www.youtube.com/@itsBrodesYT)

- [LogicalEdits](https://www.youtube.com/@LogicalEdits)
- [IceGrenade](https://www.youtube.com/@IceGrenade)
- [Madgaz](https://www.youtube.com/@MadgazGaming)
- [Program115](https://www.youtube.com/@Program115)

## Source Code

`v1.0.2-alpha.3` preserves the original contest submission while implementing essential bug fixes:
- [Google](https://drive.google.com/drive/folders/1h4bGFc-KQBhKd8BA25qrgdsaI2gws480?usp=sharing)

- [GitHub](https://github.com/ricky-i2p/monte-etna)
- [GitLab](https://gitlab.com/ricky-i2p/monte-etna)
- [Codeberg](https://codeberg.org/ricky-i2p/monte-etna)
- [Community (I2P)](http://git.community.i2p/ricky/monte-etna)
- [Datura (Onion)](http://gdatura24gtdy23lxd7ht3xzx6mi7mdlkabpvuefhrjn4t5jduviw5ad.onion/ricky/monte-etna)