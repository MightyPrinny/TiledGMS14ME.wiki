Note: I wrote this so the wording might be weird.

**Using Tiled as an external editor for MegamixEngine/MaGMML3**

**What can I do with this?**

You can make levels outside of game maker and export them as room files that can be used in the engine, you can do almost everything you can do in game maker, the exeptions being that you can’t place a group of tiles that game maker can recognize as such(all tiles will be splitted in your exported room) and tiles must be placed on a grid(you can use offsetted tile layers to get around this).

And thanks to external room loading you can easily playtest your level with a compiled MegamixEngine/MaGMML3 Devkit executable

If you are participating in MaGMML3 without custom assets(aside from custom music) this also allows you to make your level without Game Maker.

**What do I need to get started?**

You’ll need this fork of Tiled and all of your custom assets. In the case you are participating in MaGMML3 without custom assets you can also get the compiled MaGMML3 devkit from that link.  

Since you have to update the objects you can use within tiled and probably also have to update the variables that can be used in rooms loaded externally + compile the engine, this is not recommended to use if you’re adding new assets frequently.

**Guide**

After you extract everything you should get something like this:

![](https://lh3.googleusercontent.com/CwAy-SVmbz7qqs5OzFDgwfx4-GX7v_TFWUZpdOv81TTn3HrpzJGQ1TJV_LR2MmXiUaM_nSV-7D903mNc3gAdV8__Ly7vN1Ot-nXXy9w)

From now I’ll refer to this folder as the main folder.

It’s recommended that you keep this folder structure to make importing room files into tiled easier (ie to load the showcase levels).

**0. Preparations(for custom assets)**

First you’ll have to export your project to a zip from game maker so you can test your level without having to recompile every time. If you have custom objects you’ll have to run update_string_execute.sh from the meta folder of your megamix engine project folder first, in order to run it you’ll need python3 and git bash(or other bash console).

**Adding custom tilesets**

for this just copy your backgrounds/images folder from your project and replace the Backgrounds/images folder in the main folder with the backgrounds/images folder from your project

**Adding custom objects**

Delete everything from the Objects folder in the main folder and copy your objects and sprites folder from your project and your project file into the Objects folder from the main folder.

Now in Tiled click MegamixEngine->Generate Templates

![](https://lh5.googleusercontent.com/7JfQOXZwSGv1ZRuNGDqE5l6UaTsgQUw4BXVgHbQwwiVFiatx74nqu0R2Dy0Ns9E8nv_chV2w5qXRC8AsNRJhXOTIgc5CEuLGJt0H5uE)

Here you select the Objects folder from the main folder.

![](https://lh5.googleusercontent.com/qSZApHIQa5naSv8GeTJB3LbPadrseWOoHVIpw8Adit2mNygPSGGpMF0ovRLCYGo9_BBKD7PiHkn1uDrLMmYfUv57cvxnkiTtg8H9k-Qs)

(it’s recommended that you delete the templates folder first)

This process will take about a minute or less to complete.


**1. Initial Setup**

Now you have to open tiled if you haven’t and go to Edit->Preferences, then look for the Megamix Engine section and set the path to the executable of your compiled Megamix Engine project 

![](https://lh3.googleusercontent.com/EmAEh4-7i6e7d3F5RcZad8HL5XsqKwqv630ecrW5MniErpex4-Ek3m3-1jHuKFz4heNaIs03aKuDohv_unFWb_lH3qcTy0Jcb-60jVM)

Accept and create a new map using the tmx format(don’t use room files,we will export to a room file later), make sure the tile size is 16x16, for this guide maps will be saved in a new folder called “Maps” inside the main folder.

Click on View->Object Types Editor

![](https://lh5.googleusercontent.com/KEtCNfBG7xfHHQKAjT4I3rUnC1063BsEvmAVmiCU0gYiUpaL02A19N--VdOnzaxSt1MMFMjIffN_XjfloBpKlNuLxTNSjaXF8UQfbkU)

This will open a window, inside click File->Choose Object Types File… and select the types.xml file inside main folder/Objects

![](https://lh6.googleusercontent.com/5pF2CyN6l8RoGjYIZUc3Qfu2S6mB2wqnTBdi7exv4XKAtCy-TNJ26Vp8SxsRPsExL_pRKd813KlZfitVTaVqdOgIHpY01aDTU7Iy4fQv)

After that close the window and go to View->Views and toolbars->Templates, this will show the templates dock, click the little folder icon in the bottom left corner of it, this will open another folder selection window, select main folder/Objects/templates

After that you should see something like this:

![](https://lh4.googleusercontent.com/-jsn1CD_iBQsZUbWME7wK_bU3t6O1nOpu7h1u1XBxmT6vZwAXmtrEqMdQouJ7_Y5fdG49fRxIyw-EOohkI8GrGYXdlgzX_TP8nqDnVk)

**2. Making a level**

By default object snapping is not activated, to activate it go to View->Snapping->Snap to grid

In Tiled there are two types of layers, tile layers and object layers, you can only use tilesets in tile layers and only objects in object layers. Its important to note that in game maker objects are not associated with any layer. 

In game maker the default depth of layers is 1000000 and so is in Tiled, to change the depth of your layer add a property called “depth” of type int and set its number of the depth you want. In case you don’t know, depth changes the render order, things with higher depths are draw behind things with lower depths, you’ll have to set the depth manually on layers are used by objects like objTileAnimation.

To add the depth property select your tile layer and click the + sign in the properties dock

![](https://lh6.googleusercontent.com/cf1hbKx7HuCWWvMA7NC9WdXB5GCfXi1TDsf_UTuBGKmtpWZF07vWh1FhQ5rxq7evWtzx6IZAb-dfNf3hM5gC80prYsbxW7lhCNQ6Wxij)
![](https://lh3.googleusercontent.com/zzNFUFCQEU8Ffw7e69CdZVjHG5CrvD8YpFTa4IFUoiyNZVvgTu4jkE7tUt2oeEMj6H1E1C82XFMYeuv3PdHUXY8OyYtl7YVZSJgAnQY)
![](https://lh3.googleusercontent.com/QTZRIWLybGCZXJWrLRa7U-nZxPJWk32aO_pPYrsdLOoxgarOcuhngXTti2b4EFEo-G9Jr_cMJMQdd9HR3X0O06m7UorFU_vZz7GlJ-k)

Create a new object layer, we need this to be able to place objects.
To make sure views will be enabled in the exported game maker room, create an object with a generic object creation tool like the rectangle object tool and set its type to view

![](https://lh4.googleusercontent.com/826OtJx25pMVfaunWEndiT7HFwLgg6WpGt3NuCB7Fl-3unX_sjibDt-Z8qp9dK8025AuxBfC8vCUewNtNlCUdxcHJ0NumxqxEgSe5us)

In order to place tiles we need a tileset, add a new one going to File->New Tileset, make sure the tile size is 16x16 and set the source image of the tileset 

![](https://lh5.googleusercontent.com/7H4KBwBUNzgC2rU9zFLWOiZwR2ra21GwI8HFHJdOS8BYn0UhS6006o3-PdKR2ldQQoDje7YEe2wzGHNx9aB6ptvGALPE1xz29LH75VeT)
![](https://lh3.googleusercontent.com/-sOsZ7Z3Kk7LnzUkuc-7dtlQnmQO4RI6fWw8BoTH1VTkJDvJ4k31H8ZcoNwNlnOrB4IENaGE2l4TNJ8SA7QdgCAIbjqqBJXYRly6z1sp)
![](https://lh6.googleusercontent.com/oL2oj47_QIDMfIo4T14xrioGC7D5ZqhubLCwD6xsSBlt0PyyD-aQ2Ao5guEPoIOWwWWXzEMLVslNv0OvgOpcv9u5ht3DvK4MpwrhcoVA)

The tileset must have the name of its resource in game maker, which is the default, save it and it should now be available in your map(don’t close the tab that opens after you save the tileset).

In future maps to use this tileset all you have to do is open its tmx file.

**Collision**

Now we are going to setup collision for this tileset, for this you have two options, one is to use an object setter, which is also the simplest option but doesn’t support every object and generates collision once your level loads in the game and the other option is to use Tiled’s auto mapper, which can be used with any object and will consider the properties of the objects too, so you can add creation code or flip the objects if you want and they will be generated across the map with those properties, this option also generates the terrain before the game runs so once the level is inserted in game maker there won’t be any load times.

**Using the object setter**

In an isolated part of your level place the part of the tileset that will have collision.

![](https://lh6.googleusercontent.com/RgnBXYvlb1Im4Bzm41j-jBvXpoI6er-wybon2u1qWZz3nUdqWNyPYSkr1LMBfbdhswNxjGghQn99jHMSTKLmzurQxjp50PvSov19Uvx8)

 And add the collision objects on top of it, in order to do this select an object layer and use the template tool, now select a template from the templates dock and place the collision objects.

![](https://lh3.googleusercontent.com/c-GvUdmQlfUOA6xgD0JzIluMCioZ6fkL76iymVVGZaDAqHGW4-iik5XJOhYRq8ixkJ8n0VQ-oTnzMSziwYdkGqfV-5mV41vc8Mw6iJX3)

Note: Animated boss doors aren’t supported that’s why I used the other boss door in the corner.

Finally add an object setter over the top left corner of the tileset and flip it vertically

![](https://lh3.googleusercontent.com/SyWlCdWbjup7XjswWL8MKBcqF25DvRNwzeSJmFtQthSeFwhKnuDbt-9yVoUbrs-aeStABVzpbkV43cJz45IIsbYSL0hSTEmCrqAaayju)

flipping it is necessary to make it work in tiled.

**Using the auto mapper**

The automaper works using rules(regular maps with a special structure) and a rules.txt file in the folder that contains our map that lists the relative paths to the rules that will be used.

To make a new rule click Map-> New AutoMap Object Mapping rule. The program will ask you to select a tileset file, select one and a new map will be created.

![](https://lh6.googleusercontent.com/j_NA3Kc-NRl6oujysrJS9gf6OiIVNWWRthh2VgUJ3R56s7PL7gNfUbTIxwLlwAOOCWq4ne7zueIIDKKMN9Mov4pslZbnb0E4JvwQU-R-)

You’ll see that the whole tileset has been spitted and now we have three layers of which two have an underscore at the end of their name. The names of these two underscored layers is very important, after the underscore you must put the name of a layer in your map, in input you use the name of the layer that contains the tiles that will be maped and the name on output is the name of the layer were the new objects will be generated in your map, if the layer you used in output doesn’t exists it will be created.

![](https://lh3.googleusercontent.com/egp6F_S3oULlo3rJBG8pr-rxCPoZbuWSYwWMJGj7xV52CxsV5lPex_qZRrkGXu8kCfdmz5QrauCES6ClOMUnAPZsaZJio8nqGzOpB6o)

Now place the objects you want to map over their corresponding tile
As seen in the screenshot, I added isTile = true; to the boss door creation code, this makes it use the tiles its placed on instead of its default sprite.

![](https://lh4.googleusercontent.com/5aMy6b4kZ3SFXxj9sL-IrMdwUmwUhu5-WvkgK1KkJBIkGeEKCe5WR2a-ZUuXAiv8F3gKYVcv4s2xJRmzcvX3ZE3bVl1uJ46vs8li2tVs)

Now we have to save the map, for the sake of simplicity I’ll save it in the same folder as the level map as collision.tmx.

Now in the same folder as your map create a rules.txt file, this file lists the path to your collision rules, since we can use relative paths in this case I’ll just write collision.tmx.

![](https://lh5.googleusercontent.com/CaHjIFptgrvcbR-tUWtRwXuRH99-5JDZ6CHOSMo1d7L89oQJJ_-lz2txs72iV6MbrlgOLVF-Rlzzbs7eHobA3E3bYXJ2JyyW5fa-fuU)

Now you can generate collision over your map pressing a or using the option Map->AutoMap.
Make sure you delete the previously generated objects before generating them otherwise you’ll end up with duplicates.

**Placing objects, adding creation code and testing a level**

If you followed the previous steps you should know how to place objects, for this we select an object layer, then select an object from the template dock and use the template tool to place it.

Creation code is game maker code that runs when an object is created, hence the name, we can use this to set variables on objects and alter their behaviors, to know what variables you can change check the docs here https://megamixengine.github.io/objectsListing.html.

The first objects we are going to place is objDefaultSpawn which is in the Level Objects folder, Megaman will first spawn in the location of this object and the game will crash if it doesn’t exist in your level.

You can hold ctrl while you’re placing the object to temporarily halve the snapping grid.

![](https://lh6.googleusercontent.com/Y7Bs_c2G0x0VLRa_KD7KKIVsB4XF3gLw-y7TLaiXmER-Oh918zfq7OvK0zWCP15E4B5ECOLa_LIJEvNOSNTaa_SdSwAGYbuoXn1oHvue)

That should be enough to test the level, now click MegamixEngine->run. The first time you do this in a level will ask you to export the level, make sure you save it as a game maker room file inside the folder with your compiled megamix engine exe, it can be in a sub folder, if you mess this up just click File->export as. After exporting the room file the executable you previously set in preferences will run and open your level automatically.

![](https://lh4.googleusercontent.com/gN7KByR0sPETzSbmAdDC4tlvAbtd6AKm429Atzf6IlJ_dgDyFQZGzgDNso8F1AUA79saGLKp0EFSkqwxmOyE2Q4bor_r4S-1wJsQcqIQ)

**Creation code**

Lets add an enemy and creation code, for this example I’ll use fire totems. These enemies have a variable that alters their size, as seen in https://megamixengine.github.io/objects/objFireTotem.html this variable is called size, they also have a col variable that changes their color.

![](https://lh4.googleusercontent.com/W6Ev5wXOYtI68P_Ai5LfsncfpQ189HEr1cYeTfhV-Un9FVqo_6wzZHJ3Pq1iMhtC5E09UM4ULVbHzVuhPlksQ2iIBuil1W1WeSCzjgQX)

to add creation code select an object and change their code custom property in the properties dock.

![](https://lh6.googleusercontent.com/jwlf91ySG79peGR0WpTARxGERhalOY9Ym8eNFJuT2vgnpyh0xddjJxMzlh-j618ZbfdNSH-sI43_WSm-d3wurzBE5BQgO92J30h_zgIC)

![](https://lh3.googleusercontent.com/iAr55EWBqYMXTXBcZgobaSt_nFrs-oHoWGAGiAfjqPDVi81yNnY62lYY2LrWwy7k_HYbAT1dSZ0z3wSW9s_dV1t0lWAxIhP4zg0l4MPu)

**Adding music**

To add music you have to use the playMusic script in room creation code, room creation code in tiled can be added using the custom property code in the map properties, to add it click Map->Map properties and add the custom property called “code”. 

To add custom music just copy your music file into the music folder inside the folder with your executable of the game.

If you don’t remember the script you can use the option MegamixEngine->Add Music To Creation Code, this opens a window where you can input all of the values for the script.

![](https://lh3.googleusercontent.com/Niu7CLTgZad82y5kjsLRNis2PkXiVxgPJbUgVqFeoLIwzf2EI3ExZobXN3iVBjoMvCl_XAVDlBta_aDcMLSsnaYFIHhsaXMSfz2bBHz5)

here’s an example:

![](https://lh5.googleusercontent.com/bIEvr87tx_ejuyDpDJwooYqdD2ncPuAOoM5uzrCx0K0KGQTJkWkovlLyT5s8iYYoRF419ijq_pAPlOesnTCKIKxy0mTDL5_bnAGB5UBC)

Make sure you delete the line that plays music on the room creation code before using this again, this will just add the necessary line of code in a new line on your current room creation code.

**Animating tilesets**

You can animate your tileset the usual way with objTileAnimation but there’s another option,
Tiled has a built in tile animator which you can use, the exported room will use objLayerAnimation to animate your tiles, animations with the same speed and length per frame will use the same objLayerAnimation. This allows you to animate tiles without code and it removes loading times from your levels since the animation is generated when the level is exported instead of when the game starts, but the engine doesn’t have many tilesets that you can use with this feature.

It’s important to note that the object setter doesn't work with these animations and animations start at depth 2000000 by default, you can change this per tileset adding a custom property to your tileset called animationLayer or globally editing the animationLayer property of your map(the property use in the tileset has priority over this one).

As an example here’s how you would animate tstChillMan which has all of its frames in the same image.

First open the tileset and click on the movie projector icon

![](https://lh5.googleusercontent.com/AHG4zHo3hSDvNevOjwCtLO44WBVLLPagdTKf3BDczrOvfUv_034RJBsgfuWIi8A_N5WFkmkAIVOgar79Kxby5Xa2WNOnDDBUD9EOmI5Q)

Here you can animate the selected tile individually, to animate the whole tileset select the first frame of animation.

![](https://lh4.googleusercontent.com/-uy_oL6V6PabPwNEZNoSJ2NSFT2QhSrgShpd_ZIznPWwhq70zJVcHjwCFYn7Ztt7QfXkwqgk7z9MBssciAciZaxHU9UgFN8ehU1ymk5V)

Now click Generate from selection, you have to specify weather the animation is on a horizontal or vertical strip and the amount of frames and the duration of each.

![](https://lh5.googleusercontent.com/Toi9sL7_S-5TXPUAokhtzMG_dDd1omBbE9Bg-L4hO7QTaCVm0kOVCWR3Wjk_qWsVYHOg4bsjGMWtha0K21LG55NBPBzdimHgb9Cu_EoV)

After that your tiles will be animated, now if you go back to your map the tiles will be animated, you can deactivate the animations in the map editor from the view menu if it bothers you.

**3. Loading game maker rooms**

To load a level made in game maker simply open a room file and if you didn’t change the folder structure just click ok in the game maker room importer window, don’t save it as room file again if you edit the room, instead go to File->save as and save it as a tmx file.
