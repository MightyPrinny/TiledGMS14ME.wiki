Note: I wrote this so the wording might be weird.

Note 2: To lock weapons use `setWeaponLocked(objWeaponName,true/false)` and to set the weakness of objDestroyableBlock use `weakness = ds_map_find_value(global.weaponID,objWeaponName)`

Note 3: If you generated templates without the game maker project file and then generate them again with a project file, tiled will give you template not found errors after loading a level made before the new organized templates were generated, to solve this either import the last game maker room you exported or locate each template one by one. This also happens if you move a tmx level from one folder to another. This might also happen if you move an object from one folder to another inside game maker's resource tree and generate the templates again afterwards, in this last case the error is easily fixed by locating the template files manually since only one or a few files were affected.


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

![](https://image.ibb.co/gRmdgp/unnamed.png)



From now I’ll refer to this folder as the main folder.

It’s recommended that you keep this folder structure to make importing room files into tiled easier (ie to load the showcase levels).

**0. Preparations(for custom assets)**

First you’ll have to export your project to a zip from game maker so you can test your level without having to recompile every time. If you have custom objects you’ll have to run update_string_execute.sh from the meta folder of your megamix engine project folder first, in order to run it you’ll need python3 and git bash(or other bash console).

**Adding custom tilesets**

for this just copy your backgrounds/images folder from your project and replace the Backgrounds/images folder in the main folder with the backgrounds/images folder from your project

**Adding custom objects**

Delete everything from the Objects folder in the main folder and copy your objects and sprites folder from your project **and your project file** into the Objects folder from the main folder, if you don't copy your project file all templates will be in the same folder.

Now in Tiled click MegamixEngine->Generate Templates

![](https://image.ibb.co/mEyr1p/unnamed_1.png)

Here you select the Objects folder from the main folder.

![](https://image.ibb.co/nGmB1p/unnamed_2.png)

(it’s recommended that you delete the templates folder first)

This process will take about a minute or less to complete.


**1. Initial Setup**

Now you have to open tiled if you haven’t and go to Edit->Preferences, then look for the Megamix Engine section and set the path to the executable of your compiled Megamix Engine project 

![](https://lh3.googleusercontent.com/EmAEh4-7i6e7d3F5RcZad8HL5XsqKwqv630ecrW5MniErpex4-Ek3m3-1jHuKFz4heNaIs03aKuDohv_unFWb_lH3qcTy0Jcb-60jVM)

Accept and create a new map using the tmx format(don’t use room files,we will export to a room file later), make sure the tile size is 16x16, for this guide maps will be saved in a new folder called “Maps” inside the main folder.

Click on View->Object Types Editor

![](https://image.ibb.co/fVzygp/unnamed_4.png)

This will open a window, inside click File->Choose Object Types File… and select the types.xml file inside main folder/Objects

![](https://image.ibb.co/b4njMp/unnamed_5.png)

After that close the window and go to View->Views and toolbars->Templates, this will show the templates dock, click the little folder icon in the bottom left corner of it, this will open another folder selection window, select main folder/Objects/templates

After that you should see something like this:

![](https://image.ibb.co/dsZW1p/unnamed_6.png)

**2. Making a level**

By default object snapping is not activated, to activate it go to View->Snapping->Snap to grid

In Tiled there are two types of layers, tile layers and object layers, you can only use tilesets in tile layers and only objects in object layers. Its important to note that in game maker objects are not associated with any layer. 

In game maker the default depth of layers is 1000000 and so is in Tiled, to change the depth of your layer add a property called “depth” of type int and set its number of the depth you want. In case you don’t know, depth changes the render order, things with higher depths are draw behind things with lower depths, you’ll have to set the depth manually on layers are used by objects like objTileAnimation.

To add the depth property select your tile layer and click the + sign in the properties dock

![](https://image.ibb.co/dHG0u9/unnamed_7.png)
![](https://image.ibb.co/nk35u9/unnamed_9.png)
![](https://image.ibb.co/h3e9nU/unnamed_8.png)

Create a new object layer, we need this to be able to place objects.
To make sure views will be enabled in the exported game maker room, create an object with a generic object creation tool like the rectangle object tool and set its type to view

![](https://image.ibb.co/h0Lku9/unnamed_10.png)

In order to place tiles we need a tileset, add a new one going to File->New Tileset, make sure the tile size is 16x16 and set the source image of the tileset 

![](https://image.ibb.co/n22b1p/unnamed_11.png)
![](https://image.ibb.co/cAHyE9/unnamed_12.png)
![](https://image.ibb.co/dZOG1p/unnamed_13.png)

The tileset must have the name of its resource in game maker, which is the default, save it and it should now be available in your map(don’t close the tab that opens after you save the tileset).

In future maps to use this tileset all you have to do is open its tmx file.

**Collision**

Now we are going to setup collision for this tileset, for this you have two options, one is to use an object setter, which is also the simplest option but doesn’t support every object and generates collision once your level loads in the game and the other option is to use Tiled’s auto mapper, which can be used with any object and will consider the properties of the objects too, so you can add creation code or flip the objects if you want and they will be generated across the map with those properties, this option also generates the terrain before the game runs so once the level is inserted in game maker there won’t be any load times.

**Using the object setter**

In an isolated part of your level place the part of the tileset that will have collision.

![](https://image.ibb.co/dDYG1p/unnamed_14.png)

 And add the collision objects on top of it, in order to do this select an object layer and use the template tool, now select a template from the templates dock and place the collision objects.

![](https://image.ibb.co/n7VJE9/unnamed_15.png)

Note: Animated boss doors aren’t supported that’s why I used the other boss door in the corner.

Finally add an object setter over the top left corner of the tileset and flip it vertically

![](https://image.ibb.co/gM3G1p/unnamed_16.png)

flipping it is necessary to make it work in tiled.

**Using the auto mapper**

The automaper works using rules(regular maps with a special structure) and a rules.txt file in the folder that contains our map that lists the relative paths to the rules that will be used.

To make a new rule click Map-> New AutoMap Object Mapping rule. The program will ask you to select a tileset file, select one and a new map will be created.

![](https://image.ibb.co/fbCb1p/pasted_image_0.png)

You’ll see that the whole tileset has been spitted and now we have three layers of which two have an underscore at the end of their name. The names of these two underscored layers is very important, after the underscore you must put the name of a layer in your map, in input you use the name of the layer that contains the tiles that will be maped and the name on output is the name of the layer were the new objects will be generated in your map, if the layer you used in output doesn’t exists it will be created.

![](https://image.ibb.co/iivJE9/pasted_image_0_1.png)

Now place the objects you want to map over their corresponding tile
As seen in the screenshot, I added isTile = true; to the boss door creation code, this makes it use the tiles its placed on instead of its default sprite.

![](https://image.ibb.co/co4dE9/unnamed_17.png)

Now we have to save the map, for the sake of simplicity I’ll save it in the same folder as the level map as collision.tmx.

Now in the same folder as your map create a rules.txt file, this file lists the path to your collision rules, since we can use relative paths in this case I’ll just write collision.tmx.

![](https://image.ibb.co/nw577U/unnamed_18.png)

Now you can generate collision over your map pressing a or using the option Map->AutoMap.
Make sure you delete the previously generated objects before generating them otherwise you’ll end up with duplicates.

**Placing objects, adding creation code and testing a level**

If you followed the previous steps you should know how to place objects, for this we select an object layer, then select an object from the template dock and use the template tool to place it.

Creation code is game maker code that runs when an object is created, hence the name, we can use this to set variables on objects and alter their behaviors, to know what variables you can change check the docs here https://megamixengine.github.io/objectsListing.html.

The first objects we are going to place is objDefaultSpawn which is in the Level Objects folder, Megaman will first spawn in the location of this object and the game will crash if it doesn’t exist in your level.

You can hold ctrl while you’re placing the object to temporarily halve the snapping grid.

![](https://image.ibb.co/b2Yfu9/unnamed_19.png)

That should be enough to test the level, now click MegamixEngine->run. The first time you do this in a level will ask you to export the level, make sure you save it as a game maker room file inside the folder with your compiled megamix engine exe, it can be in a sub folder, if you mess this up just click File->export as. After exporting the room file the executable you previously set in preferences will run and open your level automatically.

![](https://image.ibb.co/mfUaSU/unnamed_20.png)

**Creation code**

Lets add an enemy and creation code, for this example I’ll use fire totems. These enemies have a variable that alters their size, as seen in https://megamixengine.github.io/objects/objFireTotem.html this variable is called size, they also have a col variable that changes their color.

![](https://image.ibb.co/dHtr1p/unnamed_21.png)

to add creation code select an object and change their code custom property in the properties dock.

![](https://image.ibb.co/ioZmZ9/unnamed_22.png)

![](https://image.ibb.co/gfUaSU/unnamed_23.png)

**Adding music**

To add music you have to use the playMusic script in room creation code, room creation code in tiled can be added using the custom property code in the map properties, to add it click Map->Map properties and add the custom property called “code”. 

To add custom music just copy your music file into the music folder inside the folder with your executable of the game.

If you don’t remember the script you can use the option MegamixEngine->Add Music To Creation Code, this opens a window where you can input all of the values for the script.

![](https://image.ibb.co/b4EW1p/pasted_image_0_2.png)

here’s an example:

![](https://image.ibb.co/gbMQu9/pasted_image_0_6.png)

Make sure you delete the line that plays music on the room creation code before using this again, this will just add the necessary line of code in a new line on your current room creation code.

**Animating tilesets**

You can animate your tileset the usual way with objTileAnimation but there’s another option,
Tiled has a built in tile animator which you can use, the exported room will use objLayerAnimation to animate your tiles, animations with the same speed and length per frame will use the same objLayerAnimation. This allows you to animate tiles without code and it removes loading times from your levels since the animation is generated when the level is exported instead of when the game starts, but the engine doesn’t have many tilesets that you can use with this feature.

It’s important to note that the object setter doesn't work with these animations and animations start at depth 2000000 by default, you can change this per tileset adding a custom property to your tileset called animationLayer or globally editing the animationLayer property of your map(the property use in the tileset has priority over this one).

As an example here’s how you would animate tstChillMan which has all of its frames in the same image.

First open the tileset and click on the movie projector icon

![](https://image.ibb.co/hFTfu9/pasted_image_0_3.png)

Here you can animate the selected tile individually, to animate the whole tileset select the first frame of animation.

![](https://image.ibb.co/krKW1p/pasted_image_0_4.png)

Now click Generate from selection, you have to specify weather the animation is on a horizontal or vertical strip and the amount of frames and the duration of each.

![](https://image.ibb.co/c1ZLu9/pasted_image_0_5.png)

After that your tiles will be animated, now if you go back to your map the tiles will be animated, you can deactivate the animations in the map editor from the view menu if it bothers you.

**3. Loading game maker rooms**

To load a level made in game maker simply open a room file and if you didn’t change the folder structure just click ok in the game maker room importer window, don’t save it as room file again if you edit the room, instead go to File->save as and save it as a tmx file.
