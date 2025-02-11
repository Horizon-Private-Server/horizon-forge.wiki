2/10/25: Under construction!

This page contains tips and perspective from community members who have made custom maps using Forge, but who are not part of the Forge development team.

# DeathBySnowman
This section was written by DeathBySnowman, after creating my first custom map (Starship Phoenix).

## Context
I'm not a developer, and have no experience with video game design of any kind. However, I'm an engineer and that "mindset" definitely helped me continue to forge ahead (pun intended) and put in the time and effort needed to complete Starship.

I have no reason to lie here, so I'll come right out and say it - creating a custom map is hard. There is definitely a learning curve, even with Forge. Beyond that, it takes time. It takes effort. I'd say that above all, it takes attention to detail. If you're the type of person who breezes past tiny details and hopes that things work out, or if you don't have the attention span to read [the entire main documentation page](https://github.com/Horizon-Private-Server/horizon-forge/wiki/Getting-Started) - totally get it. We live now in a world that is trying to pull your attention in all sorts of ways, and doing a pretty damn good job of it. But if that's you, I gently recommend you save your time here and help out our community in other ways. Just as much as we need new awesome maps, we need people to play on and host events on and generally just be excited about the maps that are made (Not to mention all of the other cool stuff that Dan, Badger, Moose, and Fourbolt have cooked up over the last few years for both games. It is my firm belief that if we could just get the word out about Survival, or multiplayer bots, or any number of the other amazing features and maps that already exist, we would have hundreds of active players on both games. I digress. Does this page have a word count limit?)

Anyway - I also want to say that if you are determined enough, you CAN do this. It has been my dream for a long time to make a custom map for UYA. I think I wanted to do it even before Badger and Dan made the first custom maps in the PS3 era - but it never felt possible for me to do so. To that end, creating Starship was an amazing experience which fulfilled a childhood wish. If you think you'll get something similar out of making your first map, even if no one ends up playing it, then you should absolutely try it out. I do recommend starting with a simpler map than I did. I also recommend reading through that [main documentation page](https://github.com/Horizon-Private-Server/horizon-forge/wiki/Getting-Started), and if you're more of a visual learner also checking out Dan's demo vids ([part 1](https://www.youtube.com/watch?v=r26Nk1ftxZ4) and [part 2](https://www.youtube.com/watch?v=B9UVXtCADsc)). But above all I recommend following your passion.

Still here? Here are some notes that I compiled from trial and error, and asking tons of questions in the `#mapmaking` help area on our [Discord](https://rac-horizon.com/discord).

## General
These are general tips for using Forge.
- The hierarchy is only for organization. For the most part, objects can be renamed/moved at will and it does not matter what order/subfolder the different objects fall in. HOWEVER, a couple of exceptions to this: 1) Any collision objects (instanced primitive collision quads, etc.) must be children of the `collision` object and 2) The "Multiplayer Config" Moby and any Mobys that import above that in the hierarchy from your base multiplayer map, should not be renamed/moved/disabled/deleted.
- It is very useful to create groups (or "empty parents") of objects in the hierarchy. These groups can then be moved or duplicated, or have properties applied to them as a single object. Some examples of where I used this on Starship include "tiling" the floor/wall/ceiling in the VR Arena, shifting the entire arena downward when I realized the jump pads didn't have enough "oomph", and applying minimap colors. You can select the objects in the hierarchy and then type Ctrl + Shift + G to make a group/"empty parent".
- Another very useful tool in Forge is being able to disable objects (or entire groups of objects, see last bullet point). The advantage of doing this is to remove objects from the map temporarily, without deleting them entirely. To disable or "suppress" the objects, click on the object and then un-check the box at the top of the "Inspector" sidebar.
- Be very careful with the following types of objects 1) Mobys from the base multiplayer map 2) Cuboids from the base multiplayer map 3) Splines from the base multiplayer map and 4) Ties from the base multiplayer map that have a group ID of something other than -1 (property in the Inspector window). Instead of deleting unused Cuboids, change their Type property from "player spawn" (or whatever the case may be) to "none". This trick works for both deathmatch player spawns, and siege ones at unused nodes. Disabling/deleting any of these types of objects might cause crashes. 
- You can copy/paste positions of objects by accessing the three-dot menu in the upper right corner of the "Transform" section of the Inspector window.

## Workflow
This is the general workflow for making a custom map.
1. Select a base multiplayer map and import it. This part is actually pretty important. You need to pick a map that has the Mobys you want. For example, if you want your map to have jump pads then you need to pick a base multiplayer map that has jump pads.
2. Do an initial build/patch and test to make sure that the base multiplayer map imported well.
3. Delete all Ties, Tfrags, and Shrubs from the base multiplayer map that will not be used in the final design (if unsure, just disable them). Unless your map is just the base multiplayer map with some minor changes, also delete the Collision and Occlusion.
4. If using a singleplayer map, import that.
5. Delete all Cuboids, Splines, Cameras, Occlusion, and Ambient Sounds from the singleplayer map.
6. Go through the singleplayer Ties and set the group ID of each one to `-1`.
7. Go through the singleplayer Mobys and delete the ones you don't need. Then build/patch and test the map right away to see if the remaining singleplayer Mobys are compatible, or if they will cause crashes (see testing section below). If there are crashes, disable/delete more singleplayer Mobys as needed until there are no crashes.
8. Move only the base multiplayer map Cuboids 0 and 1 (blue and red base spawns) to the singleplayer map terrain.
9. Make sure that the death plane (accessible in the parent Map object) is below the playing area of the map - otherwise there will be intermittent random deaths during testing.
10. Edit the terrain. Build/patch and test occasionally. When complete, test on PS2.
11. Move Mobys, Cuboids, and Splines from the base multiplayer map to the singleplayer map terrain. Build/patch and test OFTEN. Test on PS2 periodically.
12. If possible, disable unused Mobys/Cuboids/Splines from the base multiplayer map. This can include any `Unknown (Node Related)` Mobys, whose purpose is currently unknown even by Forge's developers. Build/patch and test immediately on both PS2 and emulator. NOTE: If you can't remove some items, just place them outside of the reachable/visible terrain on the map.
13. Iron out collision issues. Build/patch and test.
14. Bake the occlusion. Build/patch and test.
15. Make the minimap. As of this writing, there is no written guide for the minimap. Use the "part 2" video linked above, starting at the 1:19:50 mark.

## Testing
About that testing.

While you're making the map, most testing will take place on emulator using Local Play on the patched/modded ISO. Besides playability, the main thing to look for is TLB misses in the PCSX2 log window (enabled from the Tools menu). As a rule of thumb, TLB misses on PCSX2 correlate with blue screens on PS2 (although the reality is slightly more complicated than that).

Periodically, you should also test on the UNmodded ISO online with PCSX2 (TLB misses can occur online that didn't occur in local play), and on PS2. If there are TLB misses on PCSX2, there will definitely be blue screens on PS2.

Besides TLB misses, a couple of other things to look out for:
- `.wad` file size: This must be less than about 15 MB. If your `.wad` file is too large, the PCSX2 log window will output a "Trap exception at 0x00469eb8" error, and the map will not load.
- `.sound` file size: This must be less than about 1900 KB. If your `.sound` file is too large, sound effects like jumping/shooting/etc. will not play correctly in game. Singleplayer map Mobys can have sound attached to them, which increase the `.sound` file size even when those sounds don't work in-game.

## Random
Other random stuff that didn't fit anywhere else.
- In the Level Importer window, all levels have a "Core Level" but some also have other "Chunks". The rule of thumb here is that if the level has you teleport to other places without a loading screen, then that is likely to be a different "chunk".
- All collision must be in the positive quadrant (meaning that X, Y, and Z position coordinates are all positive). Also, all Moby positions must be between 0 and 1023 on all axes. Most base multiplayer maps are built in the 200s-500s on each axis. In general, custom maps should be built on top of either the base multiplayer map, or the imported singleplayer map.
- There is no "oomph" factor for jump pads. You can set the destination cuboid far above/behind the actual target spot to try to compensate, but there is a maximum height restriction regardless. For Starship Phoenix, I learned this the hard way as those jump pads are maxed out on the height. The HORIZONTAL distance traveled can be large, but not the vertical distance. Keep this in mind when designing new custom maps.
- When dealing with frame lag during testing, enable the Debug setting in the patch menu and look at the EE and GS values during the laggy moments. If the EE is above 8ms, there are likely too many Mobys being activated/some other issue with Mobys. If the GS is consistently above 10 ms, then there are occlusion issues.