This guide will walk you through creating a brand new custom map.

# Table of Contents
- [Setup](#setup)
- [Editor Layout](#editor-layout)
  - [Scene View](#scene-view)
    - [Toolbar](#toolbar)
    - [Navigation](#navigation)
    - [Selection](#selection)
    - [Object Placement](#object-placement)
  - [Hierarchy](#hierarchy)
    - [Visibility and Selectability](#visibility-and-selectability)
  - [Inspector](#inspector)
  - [Project](#project)
  - [Console](#console)
- [Importing](#importing)
  - [Importing a Base Map (Creating a New Map)](#importing-a-base-map-creating-a-new-map)
    - [Level Importer](#level-importer)
  - [Importing Singleplayer Levels](#importing-singleplayer-levels)
  - [Importing Global Assets](#importing-global-assets)
    - [Browse](#browse)
    - [Import](#import)
  - [Importing Custom Models](#importing-custom-models)
    - [Automatic Conversion](#automatic-conversion)
- [Editing](#editing)
  - [Editable Assets](#editable-assets)
    - [Legend](#legend)
  - [Texture Editing](#texture-editing)
  - [World Config](#world-config)
    - [Fog](#fog)
    - [World Lighting](#world-lighting)
    - [Death Plane](#death-plane)
  - [Creating the Loading Screen Image](#creating-the-loading-screen-image)
  - [Creating the Minimap Image](#creating-the-minimap-image)
  - [Unity Terrain To Tfrags (Custom Terrain)](#unity-terrain-to-tfrags)
  - [Collision](#collision)
    - [Collision Types](#collision-types)
    - [Static Collision](#static-collision)
    - [Instanced Collision](#instanced-collision)
      - [Instanced Tie/Shrub Collision](#instanced-tieshrub-collision)
      - [Overriding Default Collision IDs](#overriding-default-collision-ids)
      - [Instanced Primitive Collision](#instanced-primitive-collision)
  - [Occlusion](#occlusion)
    - [Defining Octants](#defining-octants)
      - [Imported Octants](#imported-octants)
      - [Octant Volumes](#octant-volumes)
        - [Optimizing](#optimizing)
        - [Omitting Negative Spaces](#omitting-negative-spaces)
    - [Building Occlusion](#building-occlusion)
- [Exporting](#exporting)
  - [Configuration](#configuration)
  - [Building](#building)
    - [Build Window](#build-window)
      - [Rebuild Section](#rebuild-section)
      - [Pack Section](#pack-section)
    - [Build Folders](#build-folders)
    - [DZO](#dzo)
      - [Configuration](#configuration-1)
      - [Building](#building-1)
    - [Patching](#patching)

# Setup

Please refer to the [[Setup Guide|Setup Guide]] for how to get Forge installed on your machine.


# Editor Layout

Now that you have a map imported it is important to learn the basic layout of the Unity Editor, and how Forge is organized.

## Scene View

The Scene View is the editor view of the level. It renders various objects, lighting, and special gizmos (editor specific controls). From within the Scene View you can select objects, interact with them, and move the view through the map.

![editor-sceneview](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/70ab1d3d-f80e-4bb8-b6ba-21a3a1971390)

### Toolbar

The bar at the top lets you configure what the view renders, the appearance of some objects, which gizmos are active, the appearance of gizmos, and how some gizmos function.

From left to right, a brief breakdown of the important toolbar items.
 - Tool Handle Position (Pivot/Center) ![editor-sceneview-toolhandleposition](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/e95d1969-9b36-4f5b-87db-d99510cd2c97)
   - For the position/rotation/scale gizmos, configures the center point of the selected object(s) between the objects origin and the center of all selected objects.
 - Tool Handle Rotation (Local/Global) ![editor-sceneview-toolhandlerotation](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/220e2838-e892-4bc1-8e5c-f0038784310f)
   - For the position/rotation/scale gizmos, switches between the selected object(s) local space coordinates or the world space coordinates.
 - Grid Visibility and Snapping ![editor-sceneview-toolgrid](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/60c21fe1-30bd-4ef8-b567-484cf10910a3)
   - Toggle the visibility of a grid in the Scene View for reference when placing objects.
   - Toggle grid snapping, forcing the placement of objects to be aligned by some grid increment.
 - Miscellaneous Gizmos Settings
   - Configure other gizmos related settings. We recommend you turn `Fade Gizmos` off.
   
      ![editor-sceneview-gizmosoptions](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/355ae1da-7f99-4ded-a83f-64f7222ea114)


### Navigation

You may navigate around the map by holding `Right Click` over the Scene View and then using `WASD`, `E`, `Q`, `Shift`, and `Mouse` to move the camera around the scene. You may configure navigation speed and easing, as well as camera clipping distances inside the Camera toolbar item.

### Selection

To select an object with the Scene View, simply `Left Click` on an object in the scene. You may also choose to `Left Click` and `Drag` to select many objects within an area.

You may use `Shift` and `Left Click` to select multiple objects one at a time.
`Left Click` on an already selected object will deselect it.

### Object Placement

With one or more objects selected, you may use the `Move`, `Rotate`, and `Scale` tools to place the object(s) in your scene.

![editor-sceneview-placement](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/17766447-1b1d-4d9b-8ed2-bd6bbe2d366d)

## Hierarchy

The Hierarchy window displays a tree view of each object in the scene. You can also use the hierarchy to select, delete, and create new objects.

> NOTE: It is important to keep the Hierarchy organized.

![editor-hierarchy](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/47046099-44da-41a8-8dad-28450e5263fb)

### Visibility and Selectability

The Hierarchy allows you to toggle both the visibility and the selectability of individual and hierarchies of objects.

![editor-hierarchy-vispick](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/dbfa1197-a635-4064-aa3c-786be9351026)

## Inspector

The Inspector window displays configurable components of the selected object(s). Almost all properties assigned to an object, including its position, rotation, scale, exist within a component that is attached to the object. This structure lets us design custom Forge components that can be added to objects to give them different properties and behaviors.

![editor-inspector-tie](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/d287085c-0bd1-48f5-b701-d24c9104f607)

## Project

The Project window is a File Explorer that lets you navigate the various assets/files within Forge. You can use this window to navigate into your newly created map's directory.

![editor-project](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/91a0b693-5997-4244-9a85-0622c1796e59)

You may also navigate to your global assets folder (`Assets/Resources/`) and filter by `Model` to browse the various assets you have available.

![editor-project-models](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/b323181f-77b4-4de6-8be2-e41cb787689a)

## Console

The Console window displays various messages, errors, and warnings from the Unity Editor and Forge tools. If you are experiencing any issues always check here first for an error.

![editor-console](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/49fbd096-3dce-4efc-9ed9-1a4a144310f9)

# Importing

Importing is the first step in making a new map. Forge does not support creating custom maps from "scratch". All custom maps are modifications of vanilla Multiplayer maps.

## Importing a Base Map (Creating a New Map)

The first step when creating a new map is to import a Multiplayer level from your Deadlocked ISO. You should choose a map that already has the assets/vehicles that you plan on using for your new map. For example, if you wanted to make a snowy map you'd probably want to choose Shaar because you can reuse many of its ice, water, and stone objects. If you aren't sure what you want yet, no worries, you can always choose a base map now and import any missing assets later.

### Level Importer

Use the top menubar to open a new Level Importer window.
> Forge > Tools > Importers > Level Importer

Inside the `Level Importer` window:
* Select `DL ISO` as the source.
* Leave `Import into Current Map` unchecked.
* Enter the name of your new map. This name will only be used in Forge.
* Select your base Multiplayer level.
* Select `Core Level` for chunk unless you are importing a map that uses `chunk1` (ie `MP_Battledome`).

![newmap-part1](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/fe957139-2510-4d71-90bb-44f0e1039d61)

Click `Import` and let the importer finish. After it is done, your editor should look a bit like the image below.

![newmap-part2](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/9be7f11f-dcc0-465c-875f-fc017380d659)


## Importing Singleplayer Levels

If you wish to import a Singleplayer level, or even parts of a Singleplayer level, you may use the `Level Importer` window to do so.
> Forge > Tools > Importers > Level Importer

Inside the `Level Importer` window:
* Select your desired source.
* Check the `Import into Current Map` toggle.
* Select the level you wish to import.
* Select `Core Level` or `Chunk1` (if level uses chunk1).
* Select which assets you wish to import into the scene.
  * Importing the `Sky` and/or `Static Collision` will overwrite the current map's `Sky`/`Static Collision`.
  * Importing the other assets will merge with the rest of the map.

  ![import-splevel-part1](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/e0b16f85-a3ac-4b14-8f6c-16601b0ebc14)

Click `Import` and let the importer finish. After it is done, your hierarchy will have a new object added with the configured assets imported. If you imported the `Static Collision` and/or `Sky`, you'll want to delete your old `Static Collision` and/or `Sky`.

![import-splevel-part2](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/9edf44d9-2823-471f-aa8f-1501483e754c)

## Importing Global Assets

If you followed the [[Setup Guide|Setup Guide]], you've imported assets from at least one Ratchet and Clank game. These assets have been placed inside `Assets/Resources/Moby`, `Assets/Resources/Shrub`, and `Assets/Resources/Tie`.

For more information on `Mobys`, `Shrubs`, and `Ties`, please refer to [[the Assets Guide|Assets]].

> NOTE: `Mobys` are not cross-compatible between games. They are also the most prone to crash PCSX2/PS2s. When importing new mobys into a map, be sure to test them immediately.

### Browse

To browse the global assets, enter `Assets/Resources/` in the Project window. 

![globalassets-browse1](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/de1f8d0d-d765-4cf6-99ec-6dce3ff69fb7)

Select the filter `Model` and the label `Tie` (search query `t:Model l:Tie`). You may also filter by label `Shrub` or `Moby` if you wish to browse those assets.

![globalassets-browse2](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/db69b4fb-baf6-4d9f-ac0b-4bc7a22a6390)

### Import

Once you find an asset you want to use, simply click and drag it into the scene view. If it hasn't already been imported, it will prompt you to import the asset into your map. Then simply place the object where desired.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/219bef94-ca8b-44ee-a803-9edae13a5363

## Importing Custom Models

Thanks to chaoticgd's work on [wrench](https://github.com/chaoticgd/wrench), we are able to convert arbitrary models into shrubs.

> NOTE: Remember that this is a PS2 game, so try and keep triangle count low on models. Always test your map on real PS2 hardware to evaluate performance.

### Automatic Conversion

The best way to work with custom models is to use the `ConvertToShrub` component.

1. Import your custom model into your map folder.
2. Drag the model from the Project window into your scene.
3. Select the object in the scene.
4. Add the `ConvertToShrub` component in the Inspector.
5. Click the `Fix` button if it appears.
6. Configure the render distance and color of the shrub instance.

> NOTE: The online servers have a "Level of Detail" setting that will force far away shrubs to not render. If this is affecting your custom models, you can configure a `Minimum Shrub Render Distance` in the `MapConfig` component.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/8731cec3-7e3a-46aa-b12d-bb054314129f

# Editing

Editing is the process of using the imported assets at your disposal to flesh out your world. What is editable is very limited. When making custom maps you will have to work within these limitations.

## Editable Assets

| Asset | Editable | Transform | Geometry | Texture | Color | Notes |
| ----- | --------- |--------- | -------- | ----- | ---- | ----- |
| Tfrag | :large_orange_diamond: | :large_orange_diamond: | :x: | :white_check_mark: | N/A | Move/scale/rotate supported. Scaling up may break in game. Recommend to stay at or below a scale of 1. |
| Tie | :large_orange_diamond: | :white_check_mark: | :x: | :white_check_mark: | :large_orange_diamond: | Instance vertex colors are supported but limited to a single color for all vertices. Non-uniform vertex colors are supported when importing an instance from an existing level. |
| Shrub | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |  |
| Moby | :large_orange_diamond: | :white_check_mark: | :x: | :white_check_mark: | :white_check_mark: |  |
| Sky | :large_orange_diamond: | N/A | :x: | :white_check_mark: | N/A |  |
| Cuboid | :white_check_mark: | :white_check_mark: | N/A | N/A | N/A |  |
| Spline | :white_check_mark: | :white_check_mark: | N/A | N/A | N/A |  |
| Area | :white_check_mark: | :white_check_mark: | N/A | N/A | N/A |  |
| World Light | :white_check_mark: | :white_check_mark: | N/A | N/A | :white_check_mark: |  |
| Collision | :white_check_mark: | :white_check_mark: | :white_check_mark: | N/A | N/A |  |
| Occlusion | :white_check_mark: | N/A | N/A | N/A | N/A | |

### Legend
| Key | Transform | Geometry | Texture | Color |
| --- | --------- | -------- | ----- | ---- |
| :x: | Cannot move/rotate/scale | Cannot edit vertices/faces | Cannot edit textures | Cannot edit instance/vertex colors |
| :large_orange_diamond: | Limited move/rotate/scale | Limited editing of textures | Limited editing of vertices/faces | Limited editing of instance/vertex colors
| :white_check_mark: | Can move/rotate/scale | Can edit vertices/faces | Can edit textures | Can edit instance/vertex colors
| N/A | Not Applicable | Not Applicable | Not Applicable | Not Applicable |

## Texture Editing

If you wish to tweak the textures on any model in your map all you have to do is open the texture you wish to edit in your favorite image editing software, make changes, and then save back to the same file. Updates will appear in Forge on save.

> NOTE: Ratchet and Clank textures store bloom information in the alpha channel. The in game opacity is always double the texture's opacity. What this means is that an opacity of 50% is fully opaque in game, an opacity of 25% is 50% transparent, and an opacity of 100% is opaque + bloom in game. 
> 
> We recommend you use an image editing software that supports working with the alpha channel.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/7dbfc8d1-b8b4-433f-bddd-73012720fdfd


## World Config

World Config parameters are stored inside your map's `MapConfig` component inside of the `Map` GameObject. These fields configure various world properties of your custom map.

### Fog

Deadlocked and UYA have support for linear fog. You can configure the fog inside the `MapConfig` component in the `Map` object.

Fog doesn't affect the distant skymesh, so it is recommended (generally) for the fog to match the color of the distant horizon.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/0a6967ba-27cc-49f1-8a61-163b4dde60d7


### World Lighting

Deadlocked and UYA use directional lights to apply lighting to all static geometry and `Mobys`. All static geometry use the first `World Light`. `Mobys` can be configured to use any `World Light`

> NOTE: Appearance of world lighting in the scene is an **approximation**. Always test on PCSX2/PS2 before finalizing any part of your map.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/8a45a047-f097-4055-b440-0cc956e23538

### Death Plane

The death plane denotes the point along the vertical axis where any player or vehicle will fall to their death. Many levels leave this value at 0 and use lethal [collision](#collision-types) for water or lava. Maps that do not have lethal water or lava tend to use the death plane to save the player from falling for 20 seconds before they inevitably die.

![world-deathheight](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/9b21ce15-35e3-457c-9f16-5007511c7724)

## Creating the Loading Screen Image

<img src="https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/db66d6e1-7d68-4167-bcbe-05d29987b3ab" width="500" alt="loading screen example" />

When the game is loading a level, a background image of the map is rendered. To create one with Forge you simply need to point the `MapConfig` component's `DL Loading Screen` field to your custom image. By default, the base map's loading screen is used. You may also use the screenshot tool inside Forge to generate a new image from the scene view.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/44fe6922-8a91-4be9-a2fe-862c34b170e5


## Creating the Minimap Image

### todo


## Unity Terrain to Tfrags

You may create Unity terrains and have them be converted automatically into tfrags. The output will never look quite the same as the original Unity terrain so it is good to regularly check the generated tfrags.

Follow this tutorial on how to create a new Terrain in Unity:

[![YT Vid](https://img.youtube.com/vi/smnLYvF40s4/0.jpg)](https://www.youtube.com/watch?v=smnLYvF40s4&t=67)

Make sure that you select your map folder as the TerrainData folder in the Terrain Toolbox window.

![image](https://github.com/user-attachments/assets/58e7bfc7-592b-44ff-abaf-b331b8a4ce20)

Then add a `Unity Terrain To Tfrags` component to the newly added Terrain object in the Hierarchy.

![Unity_2024-08-28_08-39-15](https://github.com/user-attachments/assets/b025ebca-bc5e-44b2-8283-46e4427defa8)


> NOTE: There is a hard limit of only 4 terrain layers per terrain. Anything more will be ignored by the converter.

## Collision

Forge supports a combination of "Instanced" collision and "Static" collision. Ultimately, when building, these two types of collision are baked into a single file. However their distinction in Forge is particularly useful for mapmaking.

### Collision Types

Ratchet and Clank has support for different kinds of surfaces. These surfaces affect how the character/objects interact with the surface.

Each surface type is represented by a single hexadecimal byte. The byte consists of a sound ID (first digit) and a collision type (second digit). Together they form a single collision ID. The first sound ID is always stone, the subsequent sound IDs are map dependent.

| Collision Id | Sound Id | Collision Type     | Color |
| ------------ | -------- | --------------     | ----- |
| 00           | Stone    | Swimmable Water    | <div style="width: 10px; height: 10px; background-color: #000000"></div> |
| 01           | Stone    | Acid               | <div style="width: 10px; height: 10px; background-color: #400000"></div> |
| 02           | Stone    | Magnet Wall        | <div style="width: 10px; height: 10px; background-color: #800000"></div> |
| 03           | Stone    | Water              | <div style="width: 10px; height: 10px; background-color: #C00000"></div> |
| 04           | Stone    | DreadZone Out-Of-Bounds | <div style="width: 10px; height: 10px; background-color: #004000"></div> |
| 05           | Stone    | Electricity        | <div style="width: 10px; height: 10px; background-color: #404000"></div> |
| 06           | Stone    | Non-walkable Magnet Wall | <div style="width: 10px; height: 10px; background-color: #804000"></div> |
| 07           | Stone    | Walkable Surface 1 | <div style="width: 10px; height: 10px; background-color: #C04000"></div> |
| 08           | Stone    | Non-walkable       | <div style="width: 10px; height: 10px; background-color: #008000"></div> |
| 09           | Stone    | Walkable Surface 2 | <div style="width: 10px; height: 10px; background-color: #408000"></div> |
| 0A           | Stone    | Walkable Surface 3 | <div style="width: 10px; height: 10px; background-color: #808000"></div> |
| 0B           | Stone    | Lethal Water       | <div style="width: 10px; height: 10px; background-color: #C08000"></div> |
| 0C           | Stone    | Non-walkable       | <div style="width: 10px; height: 10px; background-color: #00C000"></div> |
| 0D           | Stone    | Lethal Water (Ice Cube) | <div style="width: 10px; height: 10px; background-color: #40C000"></div> |
| 0E           | Stone    | Walkable Surface (Water Trail) | <div style="width: 10px; height: 10px; background-color: #80C000"></div> |
| 0F           | Stone    | Walkable Surface 4 | <div style="width: 10px; height: 10px; background-color: #C0C000"></div> |
| 10-1F        | Stone    | Not Solid          | |
| 20           | Level Sound 1 | Swimmable Water    | <div style="width: 10px; height: 10px; background-color: #000020"></div> |
| 21           | Level Sound 1 | Acid               | <div style="width: 10px; height: 10px; background-color: #400020"></div> |
| 22           | Level Sound 1 | Magnet Wall        | <div style="width: 10px; height: 10px; background-color: #800020"></div> |
| 23           | Level Sound 1 | Water              | <div style="width: 10px; height: 10px; background-color: #C00020"></div> |
| 24           | Level Sound 1 | DreadZone Out-Of-Bounds | <div style="width: 10px; height: 10px; background-color: #004020"></div> |
| 25           | Level Sound 1 | Electricity        | <div style="width: 10px; height: 10px; background-color: #404020"></div> |
| 26           | Level Sound 1 | Non-walkable Magnet Wall | <div style="width: 10px; height: 10px; background-color: #804020"></div> |
| 27           | Level Sound 1 | Walkable Surface 1 | <div style="width: 10px; height: 10px; background-color: #C04020"></div> |
| 28           | Level Sound 1 | Non-walkable       | <div style="width: 10px; height: 10px; background-color: #008020"></div> |
| 29           | Level Sound 1 | Walkable Surface 2 | <div style="width: 10px; height: 10px; background-color: #408020"></div> |
| 2A           | Level Sound 1 | Walkable Surface 3 | <div style="width: 10px; height: 10px; background-color: #808020"></div> |
| 2B           | Level Sound 1 | Lethal Water       | <div style="width: 10px; height: 10px; background-color: #C08020"></div> |
| 2C           | Level Sound 1 | Non-walkable       | <div style="width: 10px; height: 10px; background-color: #00C020"></div> |
| 2D           | Level Sound 1 | Lethal Water (Ice Cube) | <div style="width: 10px; height: 10px; background-color: #40C020"></div> |
| 2E           | Level Sound 1 | Walkable Surface (Water Trail) | <div style="width: 10px; height: 10px; background-color: #80C020"></div> |
| 2F           | Level Sound 1 | Walkable Surface 4 | <div style="width: 10px; height: 10px; background-color: #C0C020"></div> |
| 30-3F        | Level Sound 1 | Not Solid          | |
...
| E0           | Level Sound 7 | Swimmable Water    | <div style="width: 10px; height: 10px; background-color: #0000E0"></div> |
| E1           | Level Sound 7 | Acid               | <div style="width: 10px; height: 10px; background-color: #4000E0"></div> |
| E2           | Level Sound 7 | Magnet Wall        | <div style="width: 10px; height: 10px; background-color: #8000E0"></div> |
| E3           | Level Sound 7 | Water              | <div style="width: 10px; height: 10px; background-color: #C000E0"></div> |
| E4           | Level Sound 7 | DreadZone Out-Of-Bounds | <div style="width: 10px; height: 10px; background-color: #0040E0"></div> |
| E5           | Level Sound 7 | Electricity        | <div style="width: 10px; height: 10px; background-color: #4040E0"></div> |
| E6           | Level Sound 7 | Non-walkable Magnet Wall | <div style="width: 10px; height: 10px; background-color: #8040E0"></div> |
| E7           | Level Sound 7 | Walkable Surface 1 | <div style="width: 10px; height: 10px; background-color: #C040E0"></div> |
| E8           | Level Sound 7 | Non-walkable       | <div style="width: 10px; height: 10px; background-color: #0080E0"></div> |
| E9           | Level Sound 7 | Walkable Surface 2 | <div style="width: 10px; height: 10px; background-color: #4080E0"></div> |
| EA           | Level Sound 7 | Walkable Surface 3 | <div style="width: 10px; height: 10px; background-color: #8080E0"></div> |
| EB           | Level Sound 7 | Lethal Water       | <div style="width: 10px; height: 10px; background-color: #C080E0"></div> |
| EC           | Level Sound 7 | Non-walkable       | <div style="width: 10px; height: 10px; background-color: #00C0E0"></div> |
| ED           | Level Sound 7 | Lethal Water (Ice Cube) | <div style="width: 10px; height: 10px; background-color: #40C0E0"></div> |
| EE           | Level Sound 7 | Walkable Surface (Water Trail) | <div style="width: 10px; height: 10px; background-color: #80C0E0"></div> |
| EF           | Level Sound 7 | Walkable Surface 4 | <div style="width: 10px; height: 10px; background-color: #C0C0E0"></div> |
| F0-FF        | Level Sound 7 | Not Solid          | |

### Static Collision

Static collision is contained within a single Blender file in the root of your map folder. When you first import your base map, all collision is placed within this Blender file. This is because the game only contains the "baked" collision, and there is no perfect way to map the baked collision back to the instances that it *primarily* represents.

![collision-staticcol-project](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/762d2925-de7d-4b98-a861-57cbf5f3ac88)

You may edit the static collision directly inside of Blender. To assign a collision ID inside of Blender, assign the selected face(s) to a material with the name `col_XX` where `XX` is the collision ID in hexadecimal.

![collision-staticblender](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/b019681e-e1bc-4ae1-989e-c91bfc652781)

### Instanced Collision

Instanced collision is a way to create collision that is "attached" to instances of objects in Forge.

#### Instanced Tie/Shrub Collision

For example, if we just placed a new static object in our world we can see that it doesn't have any collision. Players, vehicles, projectiles, and the like will phase through it in game. What we want is for the object to be solid.

> NOTE: `Mobys` have their own colliders that aren't shown in Forge. We recommend you test the map in game to get an idea of a `Moby`'s collider(s).

<img width="500" src="https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/e6fcb54a-f95a-4c8d-b9ff-1bf687b813b4" alt="object no collider" />
<img width="500" src="https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/9f61388e-7a21-4ff1-a0e4-c1690b218928" alt="collision no collider" />

We could open the static collision inside of Blender and manually add this object, assign its collision IDs via materials, and save. But that would be a lot of work. Instead what we can do is select the object and toggle on `Instanced Collider` in the inspector. This will add a collider to the instance with a default collision ID. Now we can move the object around and the collider will automatically move with it.

> NOTE: Be mindful of how many triangles exist in a 4x4x4 cube. If there are too many triangles the collision will either fail to build or there will be holes in game.

![collision-instanced-collider](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/35240ea0-5179-447b-88bb-00b586dbfbe5)

#### Overriding Default Collision IDs

By default all auto-generated colliders will have the [collision ID](#collision-types) `2F` (walkable surface w/ levelsound0). You may wish to make some instances unwalkable, or maybe magnet walls. To do this, you may change the `Collider ID Overrides` per material to a new collision ID of your choice:

![Unity_2024-06-29_12-51-59](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/e2724b07-5e60-468d-a0ed-a4fec185be46)

#### Instanced Primitive Collision

There may be times where you want to use primitive shapes to create invisible walls or less dense collision in otherwise triangle-dense areas. 

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/17a69b3e-b202-4b99-aab5-b88036bb744b

## Occlusion

Occlusion is a rendering optimization where objects in the scene are omitted from rendering if they are not in view. Ratchet and Clank uses an octree to store which objects are visible in given set of 4x4x4 cubes (octants).

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/1c5a06b2-5003-480f-9249-736c5fb5de56


> Visualizing which octants can "see" the selected object.

If the player's camera is in one of those blue cubes, the selected object will be rendered (or at least considered for rendering). If the player's camera is in any other octant, the selected object will not be rendered.

Occlusion is critical for performance. The less objects that are rendered without negatively affecting the player's perception of the world (ie objects popping in and out of view), the better.

### Defining Octants

There are two parts to building good occlusion. The first is to define where these octants exist. Not every point in space is a valid occlusion octant. You must explicitly define which octants will be used to store occlusion data.

#### Imported Octants

By default when you import a level, it imports the entire level's occlusion into the project. You can select the `Occlusion Octants` object to view all the octants that were imported into the scene.

![occlusion-allview](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/09230d55-426b-462d-be2a-a993e48bb89e)

Taking a look at these white cubes can help you get an idea of what parts of your map have octants. A general rule to follow is that any place a player can get to in your map should have octants.

#### Octant Volumes

If you want to add your own octants to an area that is missing some you can do so with `Occlusion Volumes`.

1. Create a new GameObject. We recommend you group it in the hierarchy with other volumes/octants.
2. Select the new GameObject. Add a `OcclusionVolume` component.
3. Position and scale up the GameObject such that the green squares inside it fill the target area.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/df227c62-10eb-41d5-8eb9-a5abd5772ea3


##### Optimizing

While volumes are great at filling an area with octants quickly, they are highly inefficient. While performance is very important when building custom maps for a PS2 game, file size is also very important. Occlusion is one of a few parts of a level that can balloon in size. As such we want to be able to use volumes to define an area with octants, but we don't want to include octants that the player's camera wouldn't be in.

1. Position/scale the volume such that octants that are well above the ground or below the object are not included.
2. Ensure that collision is enabled for the objects in the area that will be solid.
3. Toggle `Sticky` in the `OcclusionVolume` component of the selected volume. This will only add octants to places that are within range of walkable collision.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/b8ea3046-c293-4209-be1f-aa07d931928f


##### Omitting Negative Spaces

Sometimes volumes will encompass the insides of objects, creating octants where the camera will never be. Using `Sticky` volumes won't fix this because the insides are near collision. The solution is to use an `Occlusion Graph` to build a network of nodes that an given octant must "see" for it to be valid.

1. Create a new GameObject. We recommend you group it in the hierarchy with other volumes/octants.
2. Add a `OcclusionGraph` component to the newly created GameObject.
3. Create a new child GameObject.
4. Add a `OcclusionNode` component to the child GameObject.
5. Place the child GameObject in an open space in the volume where the player's camera may be.
6. Duplicate the child and move the new node to another space.
7. Keep adding nodes until all the accessible areas in the volume have at least one node in view.
8. Select the volume and refresh the octants.
9. Check to see if the negative spaces are omitted and there aren't any positive spaces omitted. If necessary, add/remove nodes until true.

> NOTE: Octants encompass a 4x4x4 cube, so they will bleed into negative spaces but this is okay. What matters is that no octant is fully inside a negative space.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/af708b43-df8d-4e56-9d49-3b46e68368d5


### Building Occlusion

The next step after you have your new octants configured is to `Bake the Occlusion`. This process iterates every configured octant, renders the entire scene in a 360 degree view, and determines which objects are/not visible and stores the information inside each respective object.

> NOTE: Only `Ties`, `Tfrags`, and `Mobys` use occlusion.

1. Select the objects you wish to recompute occlusion for. You may select only the root level objects in the hierarchy, their children will be included in the bake.
2. Navigate the top menubar and select `Forge > Tools > Occlusion > Bake Occlusion For Selected`.
3. Wait for the Occlusion to finish baking. This will take awhile.
4. Select any object you just recomputed occlusion for and make sure `Render Octants` is toggled in the inspector before checking if the computed octants are correct.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/ef4464d2-ed57-4c89-aaa2-c90a7c1b1d04


# Exporting

Exporting will pack your custom map into a set of binary files for use on our online servers. Optionally, you may opt to have Forge generate an ISO where the base map is replaced with your custom map. While the binary files can be distributed for other to use, the modded ISO is for you to quickly test the map.

## Configuration

Inspecting the `Map` GameObject's `MapConfig` component, you will see a few configuration options for the built map.

![build-config](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/2c74ed3b-4033-4737-a039-a71920884c62)

| Setting | Description |
| ------- | ----------- |
| Map Version | This is the `version` associated with the build. Not important when testing but after a map is released you will want to increment this for every release so that people will know when their map is out-of-date. |
| Map Name | This is the name of the map as it appears in game. |
| Map Filename | This is the filename of the built map files. |
| DL Force Custom Mode | When set, the map will only appear when the give custom mode is selected. If the custom mode is hidden, then the map will be selectable and, when selected, the custom gamemode override will be hidden. Useful if creating a map for a specific custom mode. |
| DL Loading Screen | The image to use for the loading screen background, when the game is loading the map. |
| DL Minimap | The image to use for the minimap radar background image. |
| DL Mobys Included in Export | Set of moby classes that will always be build with the map, even if there are no instances of the moby in the Forge hierarchy. Don't delete any elements unless you know what you are doing. |
| Shrub Min Render Distance | Forces the `Level of Detail` patch to render shrubs at the given render distance, regardless of LOD setting. Useful for maps that use custom shrubs. |

## Building

To build, simple use the top menubar and navigate to `Forge > Builder > Rebuild`. This will rebuild the entire level and place the generated map files in the map's build folder. You can open the map's build folder by selecting the `Map` GameObject and clicking the `Open Build Folder` at the bottom of the `MapConfig` component in the inspector.

### Build Window

In many cases, you won't need to rebuild the entire map. Some rebuild stages take awhile and can slow you down. The Build Window allows you to choose what is rebuilt, speeding up the iteration process.

![image](https://github.com/user-attachments/assets/f02c0ef7-d3a8-49f7-a4f3-13cadcafcb26)

#### Rebuild Section

Below outlines what each toggle in the Rebuild section does. The cost is the relative amount of time to rebuild, where 🟢 is low cost, 🟡 is medium cost, and 🔴 is high cost.

The Pack column represents the Pack toggle(s) that must be checked for the rebuilt data to be packed into the final map files.

| Option | Description | Cost | Pack |
|--------|-------------|------|------|
| Collision | Exports the DZO collision and packs it into the game's static collision file format. | 🟡 | Assets, Level WAD |
| Cuboids/Splines/Areas/Cameras/Ambient Sounds | Exports the miscellaneous gameplay data. | 🟢 | Gameplay WAD |
| DZO | Exports the DZO version of the map to the output build folder. | 🟢 | |
| Mobys | Rebuilds the moby assets and moby instances. | 🟡 | Assets, Gameplay WAD, Level WAD |
| Shrubs | Rebuilds the shrub assets and shrub instances. | 🟡 | Assets, World Instances, Gameplay WAD, Level WAD |
| Tfrags | Rebuilds the tfrag assets. | 🟡 | Assets, Level WAD |
| Ties | Rebuilds the tie assets and tie instances. | 🟡 | Assets, World Instances, Gameplay WAD, Level WAD |
| World Lighting | Rebuilds the world lighting data. | 🟢 | Gameplay WAD |

#### Pack Section

Below outlines what each toggle in the Pack section does. The cost is the relative amount of time to pack, where 🟢 is low cost, 🟡 is medium cost, and 🔴 is high cost.

| Option | Description | Cost | Pack |
|--------|-------------|------|------|
| Assets | Packs the built assets (moby, tie, shrub, tfrag, more). | 🟡 | Level WAD |
| World Instances | Packs the built world instance (tie + occlusion, shrub + occlusion, more). | 🟡 | Level WAD (DL), Gameplay WAD (UYA) |
| Occlusion | Compresses and packs the built occlusion. | 🔴 | Assets, World Instances, Level WAD, Gameplay WAD |
| Level WAD | Packs all relevant data into the final level wad. | 🟡 | |
| Gameplay WAD | UYA/R&3 Only. Packs gameplay and world instance data into final world wad. | 🟡 | |
| Sound WAD | Packs all sounds into final sound wad. | 🟡 | |

### Build Folders

To test your map online, you must copy the contents of the build folder into your custom maps installation folder next to your ISO (PCSX2). If you get tired of manually copying the files each time, you may add your custom maps installation folder to the `DL Build Folders` inside of `Assets/ForgeSettings.asset`. Now every time you build, Forge will automatically copy the map files into your custom maps installation.

### DZO

If you're making a Deadlocked map you'll want to also build your map for DZO. This is thankfully super easy.

#### Configuration

Inside your map is `DZO` object that contains a `default camera position` object and a `sun` object.

* The default camera position is the position and starting rotation of where the DZO loading screen camera is placed. This is required.
* The sun object is the directional light that DZO will use for realtime shadows. This can be deleted if you don't need it.

The `DZO` object itself has a `DzoConfig` component that houses a few more settings.

| Setting                | Description |
| ---------------------- | ----------- |
| Export Static Geometry | Configure what objects are exported into the DZO map.<br/>This is useful if you want to export a high-res version of the map. |
| Include in Export      | Exports any additional objects that aren't already included by the previous toggles. <br/> This is where you'd put your high-res version.<br />If using `ConvertToShrub`, the high-res version will automatically be included with Shrubs (if enabled). |
| Export Misc (Lights)   | Exports lights such as the sun or other realtime lights (point/spot). |
| Post Exposure          | Increases/decreases the exposure of the rendered map in DZO. |
| Post Color Filter      | Applies the given color filter over the rendered map in DZO. |

#### Building

To build, simply navigate to the top menubar and select `Forge > Builder > Build DZO Files`. The output will be placed into the map's build folder. You can open the map's build folder by selecting the `Map` GameObject and clicking the `Open Build Folder` at the bottom of the `MapConfig` component in the inspector.

To install in DZO, find your DZO installation and navigate inside `DreadZone Online_Data/emuqt/hostfs/dl/` and copy all the map files from the build folder. Alternatively, you can add that folder to your `DL Build Folders` in `Assets/ForgeSettings.asset` (inside of Forge) to automatically copy the build files to your DZO installation.

### Patching

The built files are only useful when testing on our online servers. During most of the mapmaking process, testing is best done inside of PCSX2 with Local Play. Patching will create an ISO at the configured `Output ISO` for the target game. Inside this new ISO, the base map will be replaced with your custom map.

All you need to do to test is run the ISO in PCSX2, go to Local Play, select the base map, and start the game.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/baa52b3c-efbb-47f5-8b5a-d33a72518042
