# Kaiju Skin Select

A mod for GODZILLA (PS4, CUSA02046). Current version: **1.9.6**.

## Download

Go to **[Releases](../../releases/latest)** and download the zip for your setup:

- `Kaiju_Skin_Select_shadPS4_1.9.6.zip` for the shadPS4 emulator
- `Kaiju_Skin_Select_MinusTwo_1.9.6.zip` for Minus Two (the PC port)

**Do not download "Source code".** Those two links are made by GitHub automatically and hold only this page, not the mod.

## What it does

- Lets you choose alternate skins for each kaiju in God of Destruction and King of Kaiju: Square opens the skin bar, L1/R1 change the skin, Cross chooses.
- Adds custom characters: whole new kaiju that other people made and shared, each with its own row, model, moves and sounds. Up to 24.
- Skins and characters are added from shared pack zips (`add_skin_pack.bat`, `add_character.bat`). A mod made as a replacement file (like `ch05a_00.pac`) can be turned into a skin or a character with `convert_mod.bat`.
- It never changes your game folder, and it can be removed again at any time.
- The download contains no game files. The setup makes the mod's game files from your own copy of the game.

## What you need

- Your own copy of GODZILLA (PS4, CUSA02046), already running in shadPS4 or Minus Two.
  - shadPS4 edition: game version 01.00 or 01.01. Custom characters need 01.01.
  - Minus Two edition: game version 01.01 only.
- Python 3.10 or newer (3.12 and 3.13 are tested). The README in the zip has the download link.
- An internet connection the first time: the setup downloads numpy, pillow and scipy (about 100 MB).

## Install

**shadPS4**

1. Extract the zip (right-click, Extract All). Not inside the game folder.
2. Close shadPS4.
3. Double-click `setup.bat` and answer what the window asks.
4. Wait for `SETUP FINISHED - THE MOD IS INSTALLED`, then start the game.

**Minus Two**

1. Extract the zip.
2. Close Minus Two (the launcher and the game).
3. Double-click `setup.bat`. When it asks, drag your Minus Two folder (the one with `MinusTwo.exe`) into the window. The setup copies the mod into `mods\Kaiju_Skin_Select`.
4. Follow the rest of section 3 of the README in the zip.

**Updating:** extract the new download over your Kaiju Skin Select folder (Minus Two: copy it into the `mods` folder and answer Replace), then double-click `setup.bat` once. Your skins and characters stay. Do not set a new version up as a second folder.

The full guide, with every error message explained, is `README.txt` inside the zip.

## Uninstall

- **shadPS4:** close shadPS4, double-click `manage.bat`, type **8**, press Enter, answer **y**. Then delete the folder.
- **Minus Two:** close Minus Two and delete `mods\Kaiju_Skin_Select` (or untick the mod in the launcher under Mods & patches to only switch it off).

## Known issues

- Custom characters in online matches are a network test: they were played with two and three game windows on one PC, **not tested between PCs over the internet**.
- For online play every player needs the same version (the match code is new in 1.9.6).
- The small stage-select picture of a custom character is cut automatically from its select picture and can look dark or badly framed.
- The SAVE DATA strip on the God of Destruction menu shows the kaiju a custom character is built on. The run itself resumes as the character.
- On the King of Kaiju list the record strip is not filled in for a custom character's row.
- Two patches that use the same unused part of the game cannot be on together. Known case: *Stage 20+ (EX) 5-Kaiju Epic Boss Rush* (game 01.00).
- Minus Two edition: the acid, target mark, gauge drain and sent-out part features for custom characters were played on shadPS4 only. On Minus Two they are **untested**.

## Credits

- Kaiju Skin Select: zachrimosa_dies_illa (Discord).
- Custom characters: the method of adding rows to the kaiju list, and the list-row data this mod installs, come from the Godzilla Mod Installer by Jeto, used with his permission and rebuilt for this mod.
- Online play: the shadPS4 build that takes GODZILLA online is the work of Observer.
- Reader for the game's PhyreEngine files (`ed8pkg2gltf.py`, `lib_fmtibvb.py`): eArmada8's fork of uyjulian's ed8pkg2glb.
- Font: DejaVu fonts (`LICENSE_DEJAVU` in the zip).
- Each skin pack and character pack carries its own credits.
- GODZILLA and its characters belong to Toho; the game belongs to Bandai Namco.

## Checksums (1.9.6)

| File | Size | MD5 |
|---|---|---|
| `Kaiju_Skin_Select_shadPS4_1.9.6.zip` | 2,492,223 | `c30323630f387011b70bbe1a7af0bd0f` |
| `Kaiju_Skin_Select_MinusTwo_1.9.6.zip` | 2,451,054 | `e63fd000b4076b5e9d6b499f16511bd0` |
