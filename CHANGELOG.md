# Changes

◆ is an NGS item. ◇ is a PSO2 (classic) item.

## Version 0.9.2 (2027-01-01)

This version exports animations.

### New

- **Export Animation**: save the animation that plays, or a full scene, as two files. One is a Blender file, and the other is a GLB with the bones of the game.
- **Weapon Sheathed** for each animation: in one scene, the character can walk with a sheathed weapon and then attack with it. The weapon changes its place in the middle of the blend.

### Corrected

- A new weapon or new hair does not make a loaded animation slower. In version 0.9.1, load the animation again to correct a slow one.
- A logo or another decal on an outfit is now correct in an exported GLB. If a logo is blurry in an older GLB, export the model again.

### Known Limits

- In an animated GLB, most of the surface is some millimeters or less from the character in Blender, at the size of the game. The largest distance in our tests was 2 cm. The Blender file is exact.
- The animations play in place. The character does not move through the room.
- If a scene has the weapon in the hands and also sheathed, **Simulate Animation** does not use the weapon as an obstacle. A scarf or a skirt can go through it.

### Update from an Older Version

1. Save your work in Blender.
2. Download `pso2_character_studio-0.9.2.zip`. Do not unpack it.
3. In Blender, open **Edit > Preferences > Add-ons**.
4. Open the menu at the top right and select **Install from Disk**. Select the zip.
5. Restart Blender.

Your folders and your weapon placements stay.

## Version 0.9.1 (2026-12-31)

This version adds the items of PSO2 (classic).

### New

- **PSO2 clothes**: costumes, basewear, outerwear and innerwear.
- **PSO2 CAST parts**: bodies, arms, legs and robot heads.
- **PSO2 skins and body paints**, with the muscle slider.
- **PSO2 weapons**: 4,638 weapons, held or sheathed. Almost all have a name, and 3,243 have the icon of the game.
- **New NGS and New PSO2**: two buttons start a new character with the body of that game.
- **Races**: a new character can be a Human, a Newman, a Deuman or a CAST. A new Deuman has eyes of two colors.
- **Mixed outfits**: you can use the items of the two games together. Each item has its mark, ◆ or ◇, and the browser has a filter for each game.
- **Loading bar**: the browser opens immediately and shows the progress of the pictures. It also prepares the next page.

### Corrected

- Outerwear now follows the body when you pose or animate the character.
- A save that another program holds open for a moment now loads. The studio tries again.
- The panel tells you when an item does not show, or does not fit, because it is from the other game.

### Known Limits

- We did not compare all PSO2 items with the game.
- PSO2 weapons with metal look darker than in the game.
- About one in five PSO2 weapons has no sheathed place in its files. The studio uses the place of a similar weapon. You can move it in the panel.
- Some PSO2 weapons have loose pieces, and a few have no model that shows.
- PSO2 skins and body paints show only on a PSO2 body. Innerwear shows only on a body of its own game.
- Eyes, eyebrows and eyelashes of one game are not in the correct place on a face of the other game.
- The fingers of a PSO2 body do not move, because the body has no finger bones.
- We did not test the print model with PSO2 clothes.
- The studio reads only the saves of the present game version.

## Version 0.9.0 (2026-12-29)

The first public version.
