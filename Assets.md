# Assets

Ratchet and Clank maps are composed of a variety of different assets. Assets can be sounds, textures, models, code, or any form of data.

> NOTE: For a more complete guide on the underlying data please refer to the [wrench docs](https://github.com/chaoticgd/wrench/tree/master/docs#the-games).

## Table of Contents
- [Models](#models)
  - [Tfrags](#tfrags-tessellating-fragments)
    - [Editing](#editing)
    - [Textures](#textures)
    - [Occlusion](#occlusion)
  - [Ties (Instanced Tfrag)](#ties-instanced-tfrags)
    - [Reflection Matrix](#reflection-matrix)
    - [Vertex Colors](#vertex-colors)
    - [Occlusion](#occlusion-1)
    - [Collision](#collision)
  - [Shrubs](#shrubs)
    - [Reflection Matrix](#reflection-matrix-1)
    - [Collision](#collision-1)
    - [Other Properties](#other-properties)
  - [Mobys](#mobys)
    - [PVars](#pvars)
    - [Other Properties](#other-properties-1)
  - [Sky](#sky)
    - [Editing](#editing-2)
- [World Data]()
  - [Cuboids]()
  - [Splines]()
  - [Areas]()

## Models

There exist 5 types of models. Each type renders geometry but has additional features and/or limitations that make it useful for specific use cases.

> NOTE: For more information on Tfrags, Ties, and Shrubs please refer to this presentation: https://www.slideserve.com/dcallaway/the-technology-of-jak-amp-daxter-powerpoint-ppt-presentation

### Tfrags (Tessellating Fragments)

Developed by Naughty Dog for the Jak and Daxter series, `Tfrags` are essentially groups of faces that transition between of high and low geometries as the camera moves closer/further away.

https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/a2a47ef9-f65a-4444-ba3a-a8b63ba5c770
> Demonstrating the transition between LODs. The curved edge gains and loses an extra vertex per edge.

`Tfrags` are not instanced and as such tend to be used for unique geometry like terrain and some buildings. For an instanced version of `Tfrags` refer to [Ties](#ties-instanced-tfrags).

#### Editing

`Tfrags` are difficult to edit because the original geometry has been grouped into arbitrary fragments to optimize rendering. The door to a building, for example, may partly share a tfrag with some faces from floor of the building, and some faces from the outside ground. Making it difficult to simple move or delete the building, since some of the terrain would be moved with it.

![tfrag-delete](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/d9f361de-dacc-4036-b987-6cbb5bc7de8a)

#### Textures

Editing `tfrag` textures will be converted and packed when the map is built. Refer to the [Texture Editing guide](./GETTING_STARTED.md#texture-editing) for more information on texture editing.

#### Occlusion

`Tfrags` use [occlusion](./GETTING_STARTED.md#occlusion) to minimize overdraw. You may view which octants will render a given `tfrag` by checking the `Render Octants` toggle in the `TfragChunk` component.

![tfrag-occlusion](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/a479f727-398d-4be0-b50a-71cdf5757bde)

### Ties (Instanced Tfrags)

TIEs (Tfrag Instance Engine) are `Tfrags` that can be drawn multiple times with different transformation matrices and vertex colors. This makes them particular useful for custom maps as we can simply create a new instance of an existing `Tie` and place it where we like.

![tie-add](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/eff1fea5-d6d3-4339-99d2-597a65a5b85b)

#### Reflection Matrix

Insomniac levels often contain `Ties` whose transformation matrices cannot be decomposed into a `Position`, `Rotation`, and `Scale` without losing information. The `Reflection` matrix contains the extra information about how the instance is placed so that the `Tie` will render correctly in Forge and in game. However the matrix introduces some challenges/limitations.

Generally, the `Reflection` matrix is only useful for imported instances. For custom placed instances, it is recommended to clear the matrix.

![tie-reflection](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/9f07b3b7-fbe6-4c49-86ce-2cb5036a63f3)

#### Vertex Colors

Forge supports generated uniform vertex colors for any `Tie` instance. Instances that were imported from a level may contain non-uniform vertex colors. If left unchanged, Forge will export the instance with the non-uniform vertex colors. Forge will not properly render these colors in the editor, however. Always test your map on PS2/PCSX2 before finalizing any changes.

![tie-colors](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/2ac7c10a-81b5-4d80-a706-d1cb983022b5)

#### Occlusion

`Ties` use [occlusion](./GETTING_STARTED.md#occlusion) to minimize overdraw. You may view which octants will render a given `Tie` by checking the `Render Octants` toggle in the `Tie` component.

![tie-occlusion](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/5ac72ec1-5f78-4011-8e71-e53917305b94)

#### Collision

`Ties` may optionally have instanced collision. By default, when a level is imported, all collision is imported as a single static object. Instances such as `Ties` do not have any collision. You may enable an instanced collider, which will be generated from the rendered geometry with a default [collision ID](./GETTING_STARTED.md#collision-types).

![tie-collision](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/65246c1d-0ecb-4d62-bbbe-6fe468a28328)
> You may also override the default collider with a custom one using the `Instanced Collider Override` field in the inspector.

### Shrubs

`Shrubs` are more simple, instanced geometry. They do not tessellate like `Tfrags` and `Ties`. Most don't have any additional LODs while some do in the form of billboards. Despite the name, `Shrubs` can be used for a variety of organic and inorganic objects. They tend to be small and numerous, though there are exceptions.

#### Reflection Matrix

Insomniac levels often contain `Shrubs` whose transformation matrices cannot be decomposed into a `Position`, `Rotation`, and `Scale` without losing information. The `Reflection` matrix contains the extra information about how the instance is placed so that the `Shrub` will render correctly in Forge and in game. However the matrix introduces some challenges/limitations.

Generally, the `Reflection` matrix is only useful for imported instances. For custom placed instances, it is recommended to clear the matrix.

![shrub-reflection](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/4ed220a3-e944-44ee-93f1-17d43b10463e)

#### Collision

`Shrubs` may optionally have instanced collision. By default, when a level is imported, all collision is imported as a single static object. Instances such as `Shrubs` do not have any collision. You may enable an instanced collider, which will be generated from the rendered geometry with a default [collision ID](./GETTING_STARTED.md#collision-types).

![shrub-collision](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/3bb2b2aa-732b-474b-a8f6-3663caaf2f3c)
> You may also override the default collider with a custom one using the `Instanced Collider Override` field in the inspector.

#### Other Properties

| Property | Description |
| -------- | ----------- |
| Render Distance | How far the camera must be for the `Shrub` to not be rendered. |
| Tint | The color of the instance. | 

### Mobys

`Mobys` are non-static objects that can move, rotate, scale, spawn, despawn, and execute their own code, per instance. Examples are Ratchet, every gadget, every projectile, every mob, every vehicle, bolts, etc.

Because a `Moby` has its own code and its own properties (`PVars`), it is very easy to crash the game when editing/importing them.

#### PVars

`PVars` are a block of data that is associated with a `Moby` instance. This data is different for each `Moby` class. Meaning a puma will share the same data structure as other pumas, but a different data structure than a hoverbike, for example.

##### What is the data in a given `Moby`'s `PVars` used for?
Well that depends. Much of it could be unused. Much of it could be used as a working buffer during runtime. But much of it is often used for configuration.

##### Editing

You can edit a `Moby`'s `PVars` in the Inspector. These are populated from a [json file](../pvar_overlay.json) in Forge. These are incomplete, meaning that there will by `Mobys` that do not have `PVars` in the Inspector, but they do in game. There will also be `Mobys` that have `PVars` in the Inspector, but some fields that are used in game are missing.

You are welcome to open an issue asking for missing `PVars` to be added for a `Moby`. We also accept PRs :).

![moby-pvars](https://github.com/Horizon-Private-Server/horizon-forge/assets/2020854/dba7876b-363f-47f2-b259-ba3ddfdb4ec5)

#### Other Properties

| Property | Description |
| -------- | ----------- |
| Draw Distance | How far away the camera must be for the `Moby` to not be rendered.<br />255 is always rendered. |
| Update Distance | How far away the camera must be for the `Moby` update function to stop executing.<br />255 is always update. |
| Occlusion | Occlusion ID of the `Moby`. Often shared with other `Mobys`. |
| Light 1 | Which World Light (index) to use. |
| Color | The color of the instance. |

### Sky

The `Sky` is a special object that is rendered in the background. It is a mesh usually consisting of layers with different angular velocity. It uses vertex colors to blend the different layers together.

#### Editing

The `Sky` is currently not editable in Forge. To use another `Sky`, you must import from another level.
