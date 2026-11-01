Showtapes are an important part of the mods animatronics, luckily, you can easily create your own Showtapes with a datapack! Showtapes are stored in `<pack_id>/showtime/showtape/`. Showtapes can easily be created in-game, so I won't go over the file structure much as the mod handles that for you.

***

```json
{
  // The sound ID for the music, use a custom resource pack for custom music
  "music": "ffpackage:showtape.talking_in_your_sleep",
  // The length of your music in seconds
  "length_in_seconds": 245.0,
  // The lang entry for your showtape name
  "name": {
    "translate": "showtape.pack_id.showtape_name"
  },

  // Special bits, used for stuff like sconces, spotlights, etc
  "special": [],
  // The bits for animatronics, you will not need to edit this manually.
  "movements": {}
 
}
```

***

Showtapes are created ingame using the Showtime Programmer block, this can be found in the operator tab in the creative menu, or given with `/give @s ffpackage:showtime_programmer`. To start programming, use the faz-wrench on the programmer, and then use it on a deactivated ENDO-01. You can also link the programmer to redstone bit converters to program those.

Movement bits: The number boxes on the far left are for animatronic movements, each number corresponds to a key on your keyboard. When you press that key while programming, it'll make the animatronic do that movement! (Like in Faz-Anim)

Special bits: These bits are sent to bit converters, there are 50 bits the bit converters can use, which means you can get creative with custom shows!

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/6df9075e-2970-4f5d-810b-892ea7d24521" />

***

# ENDO-01 Bits:

The ENDO-01 has about 14 bits in total, here's a list of each of them.

* 1 - Torso Lean
* 2 - Torso Left
* 3 - Torso Right

* 4 - Left Arm Up
* 13 - Left Arm Out

* 5 - Right Arm Up
* 14 - Right Arm Out

* 6 - Head Down
* 12 - Head Up
* 7 - Head Left
* 8 - Head Right

* 9 - Jaw Down

* 10 - Left Ear Down
* 11 - Right Ear Down

***

# Programming

To start programming, enter your sound ID at the bottom (For [custom sounds](https://minecraft.wiki/w/Sounds.json), use a [resource pack](https://minecraft.wiki/w/Resource_pack)!), and the length in seconds in the top right. Press the "Start Recording" button, and control your animatronic! Recording takes as long as you've set the length in seconds to be, once recording is done, you will be prompted to save your showtape file to your PC. If you want to add on to an existing showtape file, select the "Build On Existing" button, select your showtape JSON, and then the mod will automatically fill out the length in seconds and the sound ID based on that showtape.

For creating showtapes, I recommend programming them in layers. (E.g. Torso movements > Arm movements > Head movements > Jaw movements)

***

# Putting your showtape in-game

Showtapes are stored in the datapacks `<pack_id>/showtime/showtape/` location. Putting your finished showtape JSON file in that location will automatically register it to the mod. For creating datapacks, consult the Minecraft wiki: https://minecraft.wiki/w/Data_pack