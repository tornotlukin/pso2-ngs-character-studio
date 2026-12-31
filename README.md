# PSO2:NGS Character Studio

A free Blender add-on. It imports your NGS character from its save, or starts a new NGS or PSO2 (classic) character. You can then change the outfit, the accessories and the weapon, pose or animate the character, and export a figure or a 3D model.

This is an unofficial fan project. SEGA did not make it, and has no part in it. The add-on uses the files of your own game, which must be on your computer. It only reads them.

The present version is 0.9.1. It adds the clothes, CAST parts, skins, body paints and weapons of PSO2 (classic). See [CHANGELOG.md](CHANGELOG.md) for all changes, and for the steps to update.

## What You Need

- Windows
- Blender 5.3 or newer: https://www.blender.org/download/
- The game, PSO2:NGS, on the same computer
- .NET Runtime 9.0 for Windows x64: https://dotnet.microsoft.com/download/dotnet/9.0
- PSO2 Tools, a Blender add-on by dummycount. We tested version 2.9.0: https://github.com/dummycount/blender_pso2_tools/releases

## Install

1. Install the .NET Runtime 9.0.
2. Download the zip of PSO2 Tools and the zip of the studio. Do not unpack them.
3. In Blender, open **Edit > Preferences > Add-ons**.
4. Open the menu at the top right and select **Install from Disk**. Select the zip of PSO2 Tools.
5. Do the same with the zip of the studio.
6. Restart Blender.
7. In the 3D view, press **N** and select the tab **PSO2:NGS C Studio**.
8. Click the gear in the **Character** panel. The page shows each step of the setup that is not ready.
9. Click **Find Game**, or select the folder `pso2_bin` of your game.
10. Click **Build Item List**. This takes some seconds. Do this again after a game update.

## Limits of Version 0.9

- PSO2 (classic) items load, but we did not compare all of them with the game. A PSO2 skin or body paint shows only on a PSO2 body.
- The studio reads only the saves of the present game version.
- The print model works, but it is not refined. No printer has tested it. Examine the files in a slicer before you print.
- We tested the studio on one computer, with the North American version of the game.

## License and Credits

The license is GPL-3.0-or-later. The zip contains the full source code, the license and the credits.

- PSO2-Aqua-Library by Shadowth117 (GPL-3.0): the rules for the bones and the sliders, and a list of weapon names. https://github.com/Shadowth117/PSO2-Aqua-Library
- PSO2-Salon-Tool by Shadowth117 (GPL-3.0): the layout of the character saves. https://github.com/Shadowth117/PSO2-Salon-Tool
- PSO2 Tools by dummycount (GPL): the import of the models. https://github.com/dummycount/blender_pso2_tools
