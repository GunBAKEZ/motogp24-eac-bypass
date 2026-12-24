# MotoGP 24 – EAC Bypass

This repository provides an alternative method for launching MotoGP 24 without Easy Anti-Cheat (EAC).

**Important:** This method uses Goldberg EMU/crack files. It is intended for offline/single-player use only. Restore the original Steam files before playing online.

## Download

Download the latest package from the [Releases](../../releases/latest) page.

## Installation Guide

1. Download the latest ZIP package from the [Releases](../../releases/latest) page.
2. Extract all files into your MotoGP 24 installation folder.
3. Run `switch_files.bat` to switch the game files.
4. To restore the original Steam files, run `switch_files.bat` again.

## Launch Options

If you're using season mods such as RevZone, you may need to add the `-fileopenlog` launch argument.

1. Locate `MotoGP24.exe` in your game installation folder.
2. Create a desktop shortcut.
3. Right-click the shortcut and select **Properties**.
4. In the **Target** field, add `-fileopenlog` after the closing quotation mark.

Example:

```text
"D:\Games\MotoGP24\MotoGP24.exe" -fileopenlog
```

5. Click **Apply**, then **OK**.
6. Launch the game using the shortcut.

## Switching Back to the Original Files

Run `switch_files.bat` again to restore the original Steam files before launching the game normally or playing online.

## Disclaimer

- This repository is not affiliated with Milestone, Steam, or Easy Anti-Cheat.
- Use the provided files at your own risk.
- Always keep a backup of your original game files.
