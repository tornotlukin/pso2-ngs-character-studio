# PSO2:NGS Character Studio

A free Blender add-on for the characters of PSO2:NGS and PSO2 (classic). Import your character from its save, or start a new one. Then change the outfit and the weapon, pose or animate the character, and export a figure or a 3D model.

This is an unofficial fan project. SEGA did not make it, and has no part in it. The add-on uses the files of your own game, which must be on your computer. It only reads them.

**Present version: 0.9.2** | [Download the zip](https://github.com/tornotlukin/pso2-ngs-character-studio/raw/main/pso2_character_studio-0.9.2.zip) | [See the changes](CHANGELOG.md)

## New in Version 0.9.2

- **Export Animation**: save an animation or a full scene as a Blender file and as a GLB with bones.
- **Weapon Sheathed**: each animation of a scene can have the weapon in the hands or sheathed.
- Corrected: a new weapon or new hair made the animation slower.
- Corrected: some logos on outfits were blurry in an exported GLB.

## What It Does

- **Character**: import a character save, or make a new character. Change the body, the face and the colors.
- **Outfit**: change the clothes, the CAST parts, the hair, the skin, the paints and the accessories. A browser shows the icons of the game. You can move, turn and scale each accessory.
- **Two games**: ◆ is an NGS item and ◇ is a PSO2 item. You can use them together, and the browser has a filter for each game.
- **Weapon**: put a weapon in the hands, or sheathe it on the back or the hip. You can change its position and its glow.
- **Animation**: use the weapon motions, the emotes and the hand poses of the game. Join animations in a scene, and set the eyes, the mouth and the place of the weapon for each one.
- **Animated model**: export the animation or the scene as a Blender file and as a GLB with bones.
- **Hanging parts**: let scarves, capes, skirts and long hair drop, or move with the animation and the wind.
- **Light**: select a light for the character, such as the light of the salon.
- **3D model**: export the posed character with its colors and UVs as a GLB file.
- **3D print**: make a closed model on a base for a resin or a filament printer, as STL and 3MF files.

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

## Update from an Older Version

1. Save your work in Blender.
2. Download the new zip. Do not unpack it.
3. In **Edit > Preferences > Add-ons**, select **Install from Disk** and select the zip.
4. Restart Blender.

Your folders and your weapon placements stay.

## Make Your First Figure

1. In the **Character** panel, click **Import** and select your character save (such as `.mhp` or `.fnp`). The game keeps the saves in `Documents\SEGA\PHANTASYSTARONLINE2_NA`. If you have no save, click **New NGS** or **New PSO2**.
2. In **Outfit and Accessories**, click the picture button next to an item to open the browser. Select an item.
3. In **Weapon**, select a type and a weapon.
4. In **Animation**, select a motion or an emote and load it. Move the **Frame** slider to the pose that you want.
5. In **Export Pose**, type a name and export the pose. The posed model opens in the same window. Your character file does not change.
6. In the posed model, export the 3D model (GLB), or make the print model.

## Make an Animated Scene

1. In **Animation**, select a motion or an emote and load it.
2. In **Animated Scene**, click **Add This Animation**.
3. Do steps 1 and 2 again for each animation that you want.
4. Select an animation in the list. Set its start (**Blend** or **Cut**), its repeats and its face.
5. If the weapon must be on the back or the hip in this animation, select **Weapon Sheathed**.
6. Click **Show Scene**, and play the scene.
7. In **Export Animation**, type a name and click **Export Animation**.
8. Click **Open Folder** to see the two files.

Use the GLB in other 3D programs. Use the Blender file if you want to change the keyframes, because it is an exact copy.

## The Browser

The first time that you open a page of the browser, the studio copies its icons from your game. The next time, the page opens faster.

## Limits of Version 0.9

- We tested the studio on one computer, with the North American version of the game.
- The studio reads only the saves of the present game version.
- We did not compare all PSO2 items with the game. The metal of PSO2 weapons looks darker than in the game.
- PSO2 skins and body paints show only on a PSO2 body. Innerwear shows only on a body of its own game.
- The fingers of a PSO2 body do not move.
- Animations play in place. An animated GLB is very near to the character in Blender, but it is not exact.
- The print model works, but it is not refined. No printer has tested it. Examine the files in a slicer before you print.

[CHANGELOG.md](CHANGELOG.md) has the full list of the known limits.

## License and Credits

The license is GPL-3.0-or-later. The zip contains the full source code, the license and the credits.

- PSO2-Aqua-Library by Shadowth117 (GPL-3.0): the rules for the bones and the sliders, and a list of weapon names. https://github.com/Shadowth117/PSO2-Aqua-Library
- PSO2-Salon-Tool by Shadowth117 (GPL-3.0): the layout of the character saves. https://github.com/Shadowth117/PSO2-Salon-Tool
- PSO2 Tools by dummycount (GPL): the import of the models. https://github.com/dummycount/blender_pso2_tools
