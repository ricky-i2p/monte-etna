1. Install Black Ops III.

2. Install Black Ops III Mod Tools.

3. Install Additional DLC Assets in the Mod Tools.

4. Install everything from REQUIREMENTS.md.

5. Extract, and move everything to root folder and to usermaps/zm_volcano_ou folder respectively (except from the Chaos Models folder, do NOT move the Pack a Punch folder).

6. Place the customperksfactory.luac file into usermaps/zm_volcano_ou/ui/uieditor/widets/HUD/.

7. For flamethrower weapon sounds, from the root folder go to share/raw/sound/aliases, open the user_aliases file and copy from the Readme file in Zeroy's flamethrower folder the sounds text starting from "# ====== Flamethrower =======" to the bottom of the file. Paste that into the bottom of the user_aliases file, and save.

8. For World at War weapon sounds, open ADD TO USER_ALIASES text file in Skye's WaW Pack and copy all text and paste it into the very bottom of user_aliases.csv file.

9. For the teleporter sounds, open Instructions text file in NSZ_Kino_Teleporter_v0.0.4 folder and copy the NSZ Common Sounds text from instruction #2, and paste it into the very bottom of user_aliases.csv file.

10. For the World at War HUD, it requires to place the libtiff64r.dll file from the L3akMod folder and to move or copy it over to the /bin folder in root. Recommended to create a backup of the original file in /bin first.

11. In the root folder, go to /source_data and open skye_t4_colt_m1911.gdt, and edit line 30899, "startAmmo" from 5 to 4.

12. In the root folder, go to /source_data and open skye_t4_fg42.gdt, and edit lines 32615 and 33905, "maxAmmo" from 9 to 6.

13. Open Mod Tools Launcher and wait for the gdtDB database to successfully update. Open zm_volcano_ou in Radiant to load everything.

13. Full compile, bake lights, and link.

14. Run map.