This page contains tips and perspective from community members who have made custom maps using Forge, but who are not part of the Forge development team.

# DeathBySnowman
This section was written by DeathBySnowman, after creating my first custom map (Starship Phoenix) in spring 2025. Some of the specific notes below might only apply for UYA/R&C 3. But a lot of it should apply for Deadlocked as well. I also went back and added some updates in spring 2026. However, don't assume everything on this page is 100% up to date (the best place to ask about anything Forge-related is in the mapmaking/Forge channels in the Horizon Discord and Horizon Development Discord).

## Context
I'm not a developer, and have no experience with video game design of any kind. However, I'm an engineer and that "mindset" definitely helped me continue to forge ahead (pun intended) and put in the time and effort needed to complete Starship.

I have no reason to lie here, so I'll start like this - creating a custom map is challenging. There is definitely a learning curve, even with Forge. Beyond that, it takes time. It takes effort. I'd say that above all, it takes attention to detail. If you're the type of person who breezes past tiny details and hopes that things work out, or if you don't have the attention span to read [the entire main documentation page](https://github.com/Horizon-Private-Server/horizon-forge/wiki/Getting-Started) - totally get it. We live now in a world that is trying to pull your attention in all sorts of ways, and doing a pretty damn good job of it. But if that's you, I gently recommend you save your time here and help out our community in other ways. Just as much as we need new awesome maps, we need people to play on and host events on and generally just be excited about the maps that are made (Not to mention all of the other cool stuff that Dan, Badger, Moose, Fourbolt, and others have cooked up over the last few years for both games. It is my firm belief that if we could just get the word out about Survival, or multiplayer bots, or any number of the other amazing features and maps that already exist, we would have hundreds of active players on both games. I digress. Does this page have a word count limit?)

Anyway - I also want to say that if you are determined enough, you CAN do this. It has been my dream for a long time to make a custom map for UYA. I think I wanted to do it even before Badger and Dan made the first custom maps in the PS3 era - but it never felt possible for me to do so. To that end, using Forge and creating Starship was an amazing experience which fulfilled a childhood wish. If you think you'll get something similar out of making your first map, even if no one ends up playing it, then you should absolutely try it out. I do recommend starting with a simpler map than I did, and not trying to make it a secret and surprise people (as that made it harder to ask questions). I also recommend reading through that [main documentation page](https://github.com/Horizon-Private-Server/horizon-forge/wiki/Getting-Started), and if you're more of a visual learner also checking out Dan's demo vids ([part 1](https://www.youtube.com/watch?v=r26Nk1ftxZ4) and [part 2](https://www.youtube.com/watch?v=B9UVXtCADsc)). I actually got this far without watching those, other than one bit of part 2 for the minimap. But above all I recommend following your passion.

Still here? Here are some messy notes that I compiled from trial and error, and also from asking tons of questions in the `#mapmaking` help area on our [Discord](https://rac-horizon.com/discord).

## General
These are general tips for using Forge.
- The hierarchy is only for organization. For the most part, objects can be renamed/moved at will and it does not matter what order/subfolder the different objects fall in. HOWEVER, a couple of exceptions to this: 1) Any collision items (instanced primitive collision quads, etc.) must be children of the main `collision` object. 2) The "Multiplayer Config" Moby and any Mobys that import above that in the hierarchy from your base multiplayer map, should not be renamed/moved/disabled/deleted. 3) [UPDATE: THIS LIKELY NO LONGER APPLIES] _If removing any multiplayer Mobys or adding any extra ones (extra teleporters, etc.) you'll need to replace the `88.bin` build file. You can search the Horizon Discord for `88.bin` to obtain a fresh copy of the file and get more context for why that is necessary._  
- It is very useful to create groups (or "empty parents") of objects in the hierarchy. These groups can then be moved or duplicated, or have properties applied to them as a single entity. Some examples of where I used this on Starship include "tiling" the floor/wall/ceiling in the VR Arena, shifting the entire arena downward when I realized the jump pads didn't have enough "oomph", and applying minimap colors. You can select the objects in the hierarchy and then type Ctrl + Shift + G to make a group/"empty parent".
- Another very useful tool in Forge is being able to disable objects (or entire groups of objects, see last bullet point). The advantage of doing this is to remove objects from the map temporarily, without deleting them entirely. To disable or "suppress" the objects, click on the object and then un-check the box at the top of the "Inspector" sidebar.
- Separate from this, objects can also be hidden from the view. The difference between hiding and disabling is that hidden objects will still be present in the built/patched map.
- Be very careful with the following types of objects: 1) Mobys from the base multiplayer map 2) Cuboids from the base multiplayer map 3) Splines from the base multiplayer map and 4) Ties from the base multiplayer map that have a group ID of something other than -1 (property in the Inspector window). Instead of deleting unused Cuboids, change their Type property from "player spawn" (or whatever the case may be) to "none". This trick works for both deathmatch player spawns, and siege ones at unused nodes. Disabling/deleting any of these types of objects might cause crashes. 
- You can copy/paste positions of objects by accessing the three-dot menu in the upper right corner of the "Transform" section of the Inspector window.

## Workflow
This is the general workflow for making a custom map.
1. Select a base multiplayer map and import it. This initial selection is actually pretty important, because you need to pick a map that has the Mobys you want. For example, if you want your map to have jump pads then you need to pick a base multiplayer map that has jump pads. If you want your map to have water, then you need to pick a base multiplayer map that has water.
2. Do an initial build/patch and test to make sure that the base multiplayer map imported well.
3. Delete all Ties, Tfrags, and Shrubs from the base multiplayer map that will not be used in the final design (if unsure, just disable them. Be sure not to delete Ties that have a group ID of something other than -1). Unless your map is just the base multiplayer map with some minor changes, also delete the Occlusion Octants and Ambient Sounds. The Collision and Sky will be replaced in the next step.
4. If using a singleplayer map, import that. Be sure to "Replace" the Collision and Sky.
5. Delete all Cuboids, Splines, Cameras, Occlusion, and Ambient Sounds from the singleplayer map.
6. Go through the singleplayer Ties and set the group ID of each one to `-1`.
7. Go through the singleplayer Mobys and delete the ones you don't need. Then build/patch and test the map right away to see if the remaining singleplayer Mobys are compatible, or if they will cause crashes (see testing section below). If there are crashes, disable/delete more singleplayer Mobys as needed until there are no crashes.
8. Move only the base multiplayer map Cuboids for the blue and red base spawns (usually 0, and another low number like 1 or 3) to the singleplayer map terrain.
9. Make sure that the death plane (accessible in the parent Map object) is below the playing area of the map - otherwise there will be intermittent random deaths during testing.
10. Edit the terrain. Build/patch and test occasionally. When complete, test on PS2.
11. Move Mobys, Cuboids, Splines, and Cameras from the base multiplayer map to the singleplayer map terrain. Build/patch and test OFTEN. Test on PS2 periodically.
12. If possible, disable unused Mobys/Cuboids/Splines from the base multiplayer map. This can include any `Unknown (Node Related)` Mobys, whose purpose is currently unknown even by Forge's developers. Build/patch and test immediately on both PS2 and emulator. NOTE: If you can't remove some items, just place them outside of the reachable/visible terrain on the map.
13. Work through any collision issues. Build/patch and test.
14. Define and bake the occlusion. Build/patch and test.
15. Make the minimap. As of this writing, there is no written guide for the minimap. Use the "part 2" video linked above, starting at the 1:19:50 mark.

## Testing
About that testing.

While you're making the map, most testing will take place on emulator using Local Play on the patched/modded ISO. Besides playability, the main thing to look for is TLB misses in the PCSX2 log window (enabled from the Tools menu). As a rule of thumb, TLB misses on PCSX2 correlate with blue screens on PS2 (although the reality is slightly more complicated than that).

Periodically, you should also test on the UNmodded ISO online with PCSX2 (TLB misses can occur online that didn't occur in local play), and on PS2. If there are TLB misses on PCSX2, there will definitely be blue screens on PS2.

You can change the name of your map (accessible in the parent Map object) to something like "TEST" if you wish to keep the actual identity of your map a secret while testing online.

Besides TLB misses, a couple of other things to look out for:
- `.wad` file size: This must be less than about 15 MB. If your `.wad` file is too large, the PCSX2 log window will output a "Trap exception at 0x00469eb8" error, and the map will not load.
- `.sound` file size: This must be less than about 1900 KB. If your `.sound` file is too large, sound effects like jumping/shooting/etc. will not play correctly in game. Singleplayer map Mobys can have sound attached to them, which increase the `.sound` file size even when those sounds don't work in-game.
- Frame lag: Especially relevant on PS2. When dealing with frame lag during testing, enable the Debug setting in the patch menu and look at the EE and GS values during the laggy moments. If the EE is above 8ms, there are likely too many Mobys being activated/some other issue with Mobys. If the GS is consistently above 8 ms, then there are occlusion issues. Note that the values WILL be different on PS2 vs. emulator, hence the need to test on both.

## Collision
Some notes specific to collision!
- Look at the "Collision Results Visualizer" section at the bottom of the hierarchy to see where there are collision issues. This refreshes each time the map is built.
- If any collision shows up as RED in forge, there is too much collision already in the area (as of the last collision bake) so the new collision won't be added. Otherwise, the color in Forge corresponds to the material ID chosen.
- Singleplayer collision will still work IF left at the imported location (It APPEARS to move when you move the object in Forge, but does NOT build that way). It can be reused, but might need to be cleaned up in some places (e.g. for Starship, the collision was incomplete in a couple of spots in the area that you hover across in the transport and can't walk around in the single player game).
- You can use instanced primitive collision where needed, BUT these need to be under the `collision` header in the hierarchy to be recognized. When possible, use Quads (instead of Planes or other geometry) for minimum file size.
- You can use Instanced Colliders to add collision to ties and shrubs. For singleplayer maps, you can try to use this to add collision back to selected Ties to patch any holes - BUT this could also lead there to be too much collision in an area, so don't just do it carelessly. In general, if the terrain is simple (like the platforms in the VR Arena on Starship) it is preferential to add Quads for the collision instead of relying on Instanced Colliders.
- You can add an Instanced Mesh Collider property to Tfrags by using the "Add Component" button in the Inspector window.
- You can re-add the Instanced Mesh Collider to Tfrags to re-generate the collision, but the Tfrags don't have consistent face orientation so you have to fiddle with the Recalculate Normals to get it right.
- If necessary, you can open imported collision in Blender to edit it in detail. You can do this by finding your base map folder in the Maps section of the Project browser, right-clicking on the collision and selecting Open.
- Ah, Blender. I am used to 3D CAD software but that might have actually put me at a disadvantage here because Blender's controls seemed completely different. I found it to be really difficult to do simple tasks like panning and rotating the model. After a fair amount of frustration I figured out the following:
  - You can hold down your mouse's scroll wheel to rotate. EDIT per Dan: If you enable Emulate Mouse Button 3 in the preferences, you can hold Alt to rotate instead of the scroll wheel.
  - In Edit Mode, click a vertex and then click the "." button on the numpad. This will "move" the camera to that point and allow you to see inside models.
  - You can click the hand button on the right side of the window, and then drag (KEEPING THE CURSOR STILL ON TOP OF THE HAND BUTTON) to pan the model. EDIT per Dan: You can pan by holding Shift and I think Alt/Mouse wheel and then clicking to pan.
  - I did not find a way to show a cross-section view of the collision model, which would have been very helpful. I considered buying [this add-on](https://blendermarket.com/products/section-view-plane) to be able to section the model, but ended up getting by without it. EDIT per Dan: You can use Alt + B to select a perspective box to render. This is similar to a cross section. It’s hard to explain but if you play around with it you’ll figure out how to use it effectively. I think you gotta hit Alt + B again to remove the view lock.

## Occlusion
I have (slightly) fewer notes about Occlusion, as the main written guide covered a lot of the stuff I ran into. Even if your map is a singleplayer map that had occlusion imported, it will likely be worth it to re-define the octants instead of trying to use the imported ones (I learned this the hard way twice!). And when adding new occlusion volumes, don't skip the part about occlusion graphs/omitting negative spaces! I didn't realize the performance impact that extra occlusion octants were having on Starship until two months in. Doing this can make or break the map for PS2 players. You can have as many volumes as you like, and as many occlusion nodes (that are sub-objects of a single graph) as you like.

TIP: If you're adding Ties or Tfrags to your map layout, they will be invisible by default in the as-built map. But there's a workaround. You can edit the object's properties in the "Inspector" sidebar and set the occlusion to "All Octants". This is inefficient, but good for early testing because you don't have to take the time to re-bake the occlusion on every rebuild.

ANOTHER TIP: You can create an empty object and add an OcclusionViewer component to it to "preview" the occlusion on the map. Just move the viewer object to the desired location and click "Enable" at the bottom of the Inspector window to view only the objects that are visible from that location.

Beyond that, the only major issue with the Starship occlusion was with the partially transparent Ties used in the VR Arena. In order to do those, I had to:
- Define occlusion octants all the way through to the outermost Ties, and...
- Change the layer of the inner two Ties at the top of the Inspection window to either "TransparentFX" (the one that worked for Starship), or "Ignore Raycast".

With Aquatos Sewers SP, there were issues with extra octants getting generated outside of the pipes in some areas even with Sticky toggled on - basically a square peg in a circular hole problem. In game, the walls would appear to temporarily be invisible when the camera "caught" one of those extra octants. I addressed this and optimized the occlusion by doing a few things:
- Changing the FOV (field of view) of the occlusion camera in the Map settings. In my case, I turned it up from 90 degrees to 120 and 150 to no avail. Turning it to the maximum of 179 finally fixed the issue.
- Adding even more carefully placed Occlusion Volumes around the edges and ticking the "Negate" box in the inspector - this ensures that octants will NOT be generated in those areas. I used this trick around the top edges of the main pipe, the side edges of each little circular "room", and the inside of "elbow" (corner) sections of pipe. I'm not sure if it actually worked though...if you get in this deep, feel free to ask in the Discord.
- Adding thin "Cubes" and setting them up as "occlusion walls" between certain groups of pipes. These objects must be set to the OCCLUSION_BAKE layer, then the bake will treat them as "walls" that cannot be seen through by the camera. Note that these should generally not be placed anywhere that the player can see, because everything behind them will be invisible. But they definitely helped the performance in general.

## Cameras
The cameras are a bit odd. The base multiplayer map will import with multiple Camera objects. Of these, only Camera 0 is relevant to us (Cameras 1-X have an unknown purpose). Camera 0 controls the "Waiting for Players" spinning views. In order to decipher which Cuboids (NOT Cameras) are used to define these views:
1. View the PVars for Camera 0 in the Inspector window.
2. Change the `1, 2, 4, 8` option to "4" and the `H, D, F` option to "D".
3. The result will be a human-readable table of PVars. The numbers that are not huge, not 0, and not 5 (again for unknown reasons) correspond to the Cuboid numbers of the "Waiting for Players" cameras. These Cuboids can then be moved around to set up the cameras.

## Ambient Sounds
These are not really supported in Forge, even though it looks like they are. You're sort of stuck with the ambient sounds from the base multiplayer map.

BUT - if you ask one of our map development wizards in the Discord, they might be able to help you hack it. :) For Aquatos Sewers SP, Badger helped me replace the default ambient sound (which is the one from Hoven Gorge base map) with the sound and reverb from Aquatos Sewers MP. The way I did this was:
1. Import the Ambient Sounds from Aquatos Sewers MP in Forge, which gives sounds labeled 0 (turns out to be the primary drip-drip sound) and 1 (the reverb - basically determined this through trial and error).
2. Re-size and re-position both sound objects in Forge to cover the walkable area on the map.
3. In the unpacked files for Aquatos Sewers MP, find the correct ambient sound files (this is the part that Badger helped me with). For Aquatos Sewers MP, it was 0023.
4. Figure out the equivalent ambient sound file location for your map, based on the base map (thanks again Badger). For Hoven Gorge, it was 0031.
5. Make a backup of the files at `\levels\[your level]\rc3\assets\sound_remap\sounds\0031`. Then replace all of the files in that folder with the files that were in the Aquatos Sewers MP 0023 folder.
6. Rebuild your map in Forge and test.

## Texture Modification
Custom visuals can be added to custom maps by modifying the textures of existing assets. Find the Tie or Shrub that should be edited in the Project area, right-click on one of the textures, and select "Show in Explorer" to locate that texture in File Explorer. It can then be opened in your favorite image editor software.

As the main guide says, you should use an image editor that supports the alpha channel. One such editor for this is Krita. Microsoft Paint can also be used for simple edits.

There are some limitations when it comes to editing textures.
- The texture files should always remain the same dimensions (usually 128x128 pixels or smaller) and aspect ratio.
- If pasting in an image from outside of Forge (i.e. the Internet), change the opacity (alpha channel) to 50%. This is because the 50% actually corresponds to a 100% opaque object in game, so having the opacity at anything above 50% will result in bloom.
- When testing, the images can appear pixelated or have some seemingly random colors missing. This is likely because too many overall colors are in use. To avoid this, the image can be simplified to use fewer colors (a number like 16 is recommended). If you don't know how to do this in your favorite image editing software, online tools like [this](https://onlinetools.com/image/simplify-image-colors) can help.

## Random
Other random stuff that didn't fit anywhere else.
- In the Level Importer window, all levels have a "Core Level" but some also have other "Chunks". The rule of thumb here is that if the level has you teleport to other places without a loading screen, then that is likely to be a different "chunk".
- All collision must be in the positive quadrant (meaning that X, Y, and Z position coordinates are all positive). Also, all Moby positions must be between 0 and 1023 on all axes. Most base multiplayer maps are built in the 200s-500s on each axis. In general, custom maps should be built on top of either the base multiplayer map, or the imported singleplayer map.
- There is no "oomph" factor for jump pads. You can set the destination cuboid far above/behind the actual target spot to try to compensate, but there is a maximum height restriction regardless. For Starship Phoenix, I learned this the hard way as those jump pads are maxed out on the height. The HORIZONTAL distance traveled can be large, but not the vertical distance. Keep this in mind when designing new custom maps.
- Multiplayer UYA does not support swimmable water or lava collision types, even though the single player does.
- There is no super quick way to move a node. You can select the node Moby and then use the "Select Child Mobys" option in the inspector to select all of the Mobys. However - other objects will still have to be manually selected, and each item will likely need to be positioned carefully on the new map terrain. For reference, the different objects associated with a node include:
  - Node Tie
  - Node Moby
  - Bolt Crank Moby
  - Node Turret Mobys
  - Node Spawn Cuboid
  - Node Camera Cuboid
  - (If applicable) Trooper Mobys
  - (If applicable) Trooper Splines
  - (If applicable) Vehicle Mobys
  - (If applicable) Vehicle Pad Ties
  - (If applicable) Anti-vehicle barrier Moby
  - (If applicable) Weapon crates that are tied to the node