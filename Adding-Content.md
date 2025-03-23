# Adding ROMS

NextUI automatically creates a "Roms" folder at the SD card root, containing folders for each console MinUI currently supports. You can rename these folders but you must keep the uppercase tag name in parentheses in order to retain the mapping to the correct emulator (eg. "Nintendo Entertainment System (FC)" could be renamed to "Nintendo (FC)", "NES (FC)", or "Famicom (FC)"). 

When one or more folder share the same display name (eg. "Game Boy Advance (GBA)" and "Game Boy Advance (MGBA)") they will be combined into a single menu item containing the roms from both folders (continuing the previous example, "Game Boy Advance"). This allows opening specific roms with an alternate pak.

## Disc-based games

To streamline launching multi-file disc-based games with MinUI place your bin/cue (and/or iso/wav files) in a folder with the same name as the cue file. MinUI will automatically launch the cue file instead of navigating into the folder when selected, eg. 

```
  Harmful Park (English v1.0)/
      Harmful Park (English v1.0).bin
      Harmful Park (English v1.0).cue
```


For multi-disc games, put all the files for all the discs in a single folder. Then create an m3u file in that folder (just a text file containing the relative path to each disc's cue file on a separate line) with the same name as the folder. Instead of showing the entire messy contents of the folder, MinUI will launch the appropriate cue file, eg. For a "Policenauts" folder structured like this:

```
  Policenauts (English v1.0)/
    Policenauts (English v1.0).m3u
    Policenauts (Japan) (Disc 1).bin
    Policenauts (Japan) (Disc 1).cue
    Policenauts (Japan) (Disc 2).bin
    Policenauts (Japan) (Disc 2).cue
```

The m3u file would contain just:

```
  Policenauts (Japan) (Disc 1).cue
  Policenauts (Japan) (Disc 2).cue
```

When a multi-disc game is detected the in-game menu's Continue item will also show the current disc. Press left or right to switch between discs.

MinUI also supports chd files and official pbp files (multi-disc pbp files larger than 2GB are not supported). Regardless of the multi-disc file format used, every disc of the same game share the same memory card and save state slots.

## Collections

A collection is just a text file containing an ordered list of full paths to rom, cue, or m3u files. These text files live in the "Collections" folder at the root of your SD card, eg. "/Collections/Metroid series.txt" might look like this:

```
  /Roms/GBA/Metroid Zero Mission.gba
  /Roms/GB/Metroid II.gb
  /Roms/SNES (SFC)/Super Metroid.sfc
  /Roms/GBA/Metroid Fusion.gba
```

## Display names

Certain (unsupported arcade) cores require roms to use arcane file names. You can override the display name used throughout MinUI by creating a map.txt in the same folder as the files you want to rename. One line per file, `rom.ext` followed by a single tab followed by `Display Name`. You can hide a file by adding a `.` at the beginning of the display name. eg.
	
```
  neogeo.zip	.Neo Geo Bios
  mslug.zip	Metal Slug
  sf2.zip	Street Fighter II
```

# Adding BIOS

Some emulators require or perform much better with official bios. NextUI is strictly BYOB. Place the bios for each system in a folder that matches the tag in the corresponding "Roms" folder name (eg. bios for "Sony PlayStation (PS)" roms goes in "/Bios/PS/"),

Bios file names are case-sensitive:

```
   FC: disksys.rom
   GB: gb_bios.bin
  GBA: gba_bios.bin
  GBC: gbc_bios.bin
   MD: bios_CD_E.bin
       bios_CD_J.bin
       bios_CD_U.bin
   PS: psxonpsp660.bin
 MGBA: gba_bios.bin
  PCE: syscard3.pce
  PKM: bios.min
  SGB: sgb.bios
```

# Adding BoxArt

NextUI looks for accompanying media for each emulator under /Roms/<Emulator>/.media folder.
Create the .media folder if not already present.
Put an image in PNG format with the exact same name as the ROM file.

For example:


 ```
 SD_CARD
 ├─ .media/
 │  ├─ Collections.png
 │  ├─ Recently Played.png
 ├─ Collections/
 │  ├─ Collection_1.png
 │  ├─ Collection_2.png
 ├─ Roms/
 │  ├─ .media/
 │  │  ├─ GBA.png
 │  │  ├─ SFC.png
 │  │  ├─ Custom Emulator Name (GBC).png
 │  │  ├─ etc...
 ├─ Tools/
 │  ├─ .media/
 │  │  ├─ tg5040.png
 ```

NextUI will automatically scale or resize the media file.


# RetroArch compatible SRM Saves

By default, NextUI uses the same ROM save format as MinUI: `filename.ext.sav`

If you need your saves to be compatible with RetroArch (e.g., `filename.srm`), create an empty file named `use_srm_saves` and place it in the following directory: `.userdata/shared/`

**Example:** `.userdata/shared/use_srm_saves`

This will enable SRM save format for RetroArch compatibility.

**⚠ Warning**: This does not rename or convert existing save files. You will need to manually rename or migrate your old saves if necessary.

# Adding Additional Emulators

TBA

# Adding Tools

TBA