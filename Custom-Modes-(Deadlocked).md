Forge has built-in support for some of Horizon's Custom Gamemodes for Ratchet: Deadlocked. Below are guides on how to add support for them to your maps.

# Table of Contents
- [Collectathon](#collectathon)
- [Obstacle Course](#obstacle-course)
- [Prop Hunt](#prop-hunt)

# Collectathon

Collectathon is a simple gamemode where player's try and collect gold bolts placed around the map. Some gold bolts are tucked away in corners, some are placed outside the map and require players to discover ways to get out of bounds.

> NOTE: Gold Bolts placed for Collectathon are only visible to players when they select the Collectathon gamemode in the patch menu. They will not appear in normal games and as such can be added to any map.

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/39716d28-079c-4914-9cf0-ce131d03e5d2" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/7cf18c6f-ae2d-4043-8661-f8cb52556586" />

## Setup

1. With your forge map open, click on the GameObject tab in the menu bar and navigate to `Forge > Collectathon > Create Collectathon Data`. This will create a new GameObject called `Collectathon`.

<img width="700" height="360" alt="image" src="https://github.com/user-attachments/assets/8068ba06-2278-4c96-82dd-46212df81f8e" />

2. Now do the same thing except select the `Create Bolt` option instead. This will place a new bolt in the scene. Place this moby where you'd like the player to collect it. 

<img width="1030" height="318" alt="image" src="https://github.com/user-attachments/assets/7ea84ca8-171e-40c5-a0ba-ec4e41d62a5d" />

3. Configure the newly place gold bolt's pvars. You can change the difficulty to reflect how hard you think this bolt is to find. You can also toggle `Blip` if you'd like to assist players and have a star to appear on the radar where the bolt is.

<img width="410" height="435" alt="image" src="https://github.com/user-attachments/assets/4228f0ca-0974-4d18-828e-cec9c367e4bc" />

4. Duplicate the bolt you just placed and put it somewhere else. You can repeat this process 63 times (or until you're satisfied).


# Prop Hunt

Prop Hunt is a mode where players become mobys and have to hide from the seekers until time runs out.

> NOTE: Maps made for Prop Hunt can only be used for Prop Hunt. 

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/510f634a-0e9a-474a-9057-0ec946f84c53" />

## Best Practices

1. When adding prop mobys, be sure to test them frequently to make sure they don't crash.
2. There is a hard limit how many mobys can be packed into the map files, make sure to test frequently. If your game crashes on load try disabling a couple mobys and trying again.
3. You can set the `DL Force Custom Mode` to `None` and enable `Reload Custom Map` in the patch game settings for quicker testing.
4. If your sound wad is too large you can delete the Sound/ folder of some of your prop mobys in their respective `/Assets/Maps/MAPNAME/Mobys/rc4/MOBY_ID/` folder. Don't delete the sounds for the morph animals as they are used by prop hunt.

## Setup

1. With your forge map open, click on the `Map` GameObject. Navigate to the Inspector and scroll all the way down to the `Code Manager` script. Make sure the `Enabled` is toggled on.

<img width="412" height="241" alt="image" src="https://github.com/user-attachments/assets/d1283584-b4f7-4b6b-a072-747eba61a179" />


2. Next click on the GameObject tab in the menu bar and navigate to `Forge > HnS > Create Prop Hunt Data`. This will create a new GameObject called `Prop Hunt`. Here you can configure various parameters like how many props to spawn, how large/small they can be, and how many can be drawn at once. You can leave these default if you want.

<img width="412" height="634" alt="image" src="https://github.com/user-attachments/assets/48fe161c-2007-4574-85eb-d394729bc000" />

3. Create at least one cuboid to spawn props in. The `Cuboid Type` should be set to `None`, and the cuboid itself should cover the surfaces that you want to spawn props in. Keep in mind that the spawner will start at the top of the cuboid and raycast down. It will only spawn props on walkable collision. For this reason try and avoid having the top of the cuboid above ceilings or covering OOB areas.

<img width="500" height="270" alt="image" src="https://github.com/user-attachments/assets/3b12b9a9-f663-4729-ad57-d072318fff6d" />

4. If your map doesn't already have an Area defined, navigate to `GameObject > Forge > Misc > Area`. By default, Prop Hunt uses the first area in the map to know which cuboids to randomly spawn props in at the start of the game. Go ahead and add your spawn cuboids to this area.

<img width="377" height="207" alt="image" src="https://github.com/user-attachments/assets/788b849f-cdfc-40e4-b472-e429d12a8515" />

5. Create a new GameObject at 0,0,0 called `Prop Mobys`. Next, go ahead and add all the mobys you'd like to have as props to this GameObject. You can offset, rotate, and scale these mobys to adjust their default spawn parameters. Note that some mobys like the Hovership, Node Base, and Hacker Orb will lead to crashes in some cases, and should be avoided.

<img width="1120" height="448" alt="image" src="https://github.com/user-attachments/assets/2255d593-c0c6-4efd-9a7e-e168ad932f23" />

6. Select all of the prop mobys and set their `Group Id` to `123`.

<img width="700" height="360" alt="image" src="https://github.com/user-attachments/assets/c19e5b99-a3cf-4f2c-9f98-afeee237a58d" />

7. Last but not least set your `DL Force Custom Mode` to `Hide And Seek`. And you're good to go!

<img width="398" height="264" alt="image" src="https://github.com/user-attachments/assets/3809eeaa-e5c0-4d13-8632-821ee9f20ea1" />
