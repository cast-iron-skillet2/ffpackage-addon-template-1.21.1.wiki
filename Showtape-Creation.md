**Note:** replace all instances of "pack_id" with your packs id (e.g. ffpackage, my_showtape_pack, showtape_expansion)

# Creating a custom Showtape
To get started, you need a custom Resource Pack and Data pack. You can either make these from scratch, or use these templates: 

[Showtape Example Packs.zip](https://github.com/user-attachments/files/34258234/Showtape.Example.Packs.zip)

If you are new to creating data packs and resource packs, please use the following guides.
### Data pack tutorial:

https://www.youtube.com/watch?v=E0BLq5Ll37c

https://minecraft.wiki/w/Tutorial:Creating_a_data_pack

### Resource pack tutorial:

https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack

***

Before anything else, you need the showtape music. Grab an audio of your choice, make sure it's .ogg! (If its not, use a program like Audacity to convert it to .ogg) And make sure the audio channel is "mono", not "stereo". (Again, you can use Audacity to save it as mono) Place the audio file in your resource packs `assets/pack_id/sounds/showtape/{AUDIO_FILE}` directory! Now, create a `sounds.json` file in your resource packs `assets/pack_id/` directory. In the sounds.json file, paste this in. (Or modify the variables if you're using the template pack)

```json
{
  // Make sure you remove these comments before trying it out in-game!
  // Otherwise your resource pack will fail

  // Name of your showtape
  "showtape.{SHOWTAPE_NAME}": {
    "sounds": [
      {
        // The name of your music audio file
        "name": "pack_id:showtape/{SHOWTAPE_NAME}",
        // Make sure you keep this set to true!
        "stream": true
      }
    ]
  }
}
```

Now, enable your custom resource pack in-game. After this, you're ready to program your custom showtape!

## Programming a Showtape in-game

Showtape files are created with the Showtime Programmer block, found in the operator tab in the creative menu. (Or you can use `/give @s ffpackage:showtime_programmer`) Use the faz-wrench to link the programmer block to the animatronic you want to program, and the Redstone Bit Converters you want to program as well! You can only program one animatronic at a time, but you can link multiple bit converters to the programmer.

In the programmer menu, there's a list of numbers next to number boxes on the left of the screen under "Movement Bits". The numbers beside the number box are the number keys on your keyboard, and the numbers inside of the number boxes are bits that the animatronic you're programming will respond to. For example, if you have the number key 5 set to the bit 1, pressing the number key 5 while recording will cause the animatronic to lean forwards.

The list to the right of the movement bits, titled "Special Bits" are the bits that get sent to the Redstone Bit Converters. These are the same as movement bits, pressing a key will make the corresponding bit converter activate. Special bits can be programmed in any way, and you're not limited to using the mods built-in showtape setup with them!

Here's a video guide to help: https://www.youtube.com/watch?v=8dKfqtycYrE
***
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/6df9075e-2970-4f5d-810b-892ea7d24521" />

***

<details>

<summary>ENDO-01 Bit map</summary>

# ENDO-01 Bits:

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

</details>

Now once you have all of your animatronic's and lights set up, take your finalized showtape file and put it in your data packs `pack_id/showtime/showtape/{SHOWTAPE_FILE}` directory. Before you test it out in-game, you need to change your showtape's name. At the bottom of your showtape file, there should be this piece of code:
```JSON
  "name": {
      "translate": "showtape.mod_id.showtape_name"
  }
```
Replace "showtape.mod_id.showtape_name" with "showtape.pack_id.{SHOWTAPE_NAME}". Now back in your resource pack create the directory and file `pack_id/lang/en_us.json`. in the `en_us.json` file, add this language entry:
```JSON
{
    "showtape.pack_id.{SHOWTAPE_NAME}": "{SHOWTAPE_NAME}"
}
```
## Putting the Showtape in my world
Now that you have everything set up, put your custom resource pack in your `resourcepacks` folder (Or drag and drop it into the resource pack menu) and enable it. Put your custom data pack in your worlds `datapacks` and, while in the world, run the command `/datapack enable {YOUR_CUSTOM_DATAPACK}`! And finally, your custom showtape should now appear in the "writer" menu on the Fazbear Workstation!

## Extra resources
### Data pack tutorial:

https://www.youtube.com/watch?v=E0BLq5Ll37c

https://minecraft.wiki/w/Tutorial:Creating_a_data_pack

### Resource pack tutorial:

https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack