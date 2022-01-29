Table of Contents
---

- [Wiki documents](#wiki-documents)
- [Folders](#folders)
- [C# Classes](#c-classes)
- [Event Functions](#event-functions)
- [Enum Items](#enum-items)
- [Assets](#assets)
    - [Base Asset Name - `Prefix_BaseAssetName_Variant_Suffix`](#base-asset-name-prefix_baseassetname_variant_suffix)
    - [Asset Name Modifiers](#asset-name-modifiers)
- [Scenes](#scenes)
- [Scriptable Objects](#scriptable-objects)
- [Scene objects](#scene-objects)
- [Object tags](#object-tags)

---

# Wiki documents

Wiki document pages and folders should be named using **PascalCase** with `-` as space character.

---

# Folders

<!-- omit in toc -->
#### Always Use Pascal Case
PascalCase refers to starting a name with a capital letter and then instead of using spaces, every following word also starts with a capital letter. For example, `DesertEagle`, `RocketPistol`, and `ASeriesOfWords`.

<!-- omit in toc -->
#### Never Use Spaces
Spaces can cause various engineering tools and batch processes to fail. Ideally project's root also contains no spaces and is located somewhere such as `D:\Project` instead of `C:\Users\My Name\My Documents\Unity Projects`.

<!-- omit in toc -->
#### Never Use Unicode Characters And Other Symbols
If one of your game characters is named 'Zoë', its folder name should be `Zoe`. Unicode characters can be worse than spaces for engineering tools and some parts applications don't support Unicode characters in paths either.

Related to this, if your project has and your computer's user name has a Unicode character (i.e. your name is `Zoë`), any project located in your `My Documents` folder will suffer from this issue. Often simply moving your project to something like `D:\Project` will fix these mysterious issues.

Using other characters outside `a-z`, `A-Z`, and `0-9` such as `@`, `-`, `_`, `,`, `*`, and `#` can also lead to unexpected and hard to track issues on other platforms, source control, and weaker engineering tools. 

---

# C# Classes

At first, classes should be properly organized in their namespaces. See [project organization][p-organization-namespaces] for more details.

Classes should be named using **Pascal Case** standard. If class inherits from other class it can contain its parrent name as preffix or suffix (that tepends of name context). If it is really mandatory class can be a *variant* with a suffix (this probably will be implemented in GUI classes).

Example:

    ToolsWindow_Radial.cs
    ToolsWindow_Rectangular.cs

---

# Event Functions

<!-- omit in toc -->
#### All Functions Should Be Verbs
All functions and events perform some form of action, whether its getting info, calculating data, or causing something to explode. Therefore, all functions should start with verbs. They should be worded in the present tense whenever possible. They should also have some context as to what they are doing.

<!-- omit in toc -->
#### Event Handlers and Dispatchers Should Start With `On`
Any function that handles an event or dispatches an event should start with `On` and continue to follow [the verb rule][verb-rule].

Examples:

* `OnDeath` - Common collocation in games
* `OnPickup`
* `OnReceiveMessage`
* `OnMessageRecieved`
* `OnTargetChanged`
* `OnClick`
* `OnLeave`

---

# Enum Items

Enums use **PascalCase** and use singular names for enums and their values. Exception: bit field enums should be plural. Enums can be placed outside the class space to provide global access.

---

# Assets

### Base Asset Name - `Prefix_BaseAssetName_Variant_Suffix`
All assets should have a *Base Asset Name*. A Base Asset Name represents a logical grouping of related assets. Any asset that is part of this logical group 
should follow the the standard of  `Prefix_BaseAssetName_Variant_Suffix`.

Keeping the pattern `Prefix_BaseAssetName_Variant_Suffix` in mind and using common sense is generally enough to warrant good asset names. Here are some detailed rules regarding each element.

`Prefix` and `Suffix` are to be determined by the asset type through the following [Asset Name Modifier](#asset-name-modifiers) tables.

`BaseAssetName` should be determined by short and easily recognizable name related to the context of this group of assets. For example, if you had a character named Bob, all of Bob's assets would have the `BaseAssetName` of `Bob`.

For unique and specific variations of assets, `Variant` is either a short and easily recognizable name that represents logical grouping of assets that are a subset of an asset's base name. For example, if Bob had multiple skins these skins should still use `Bob` as the `BaseAssetName` but include a recognizable `Variant`. An 'Evil' skin would be referred to as `Bob_Evil` and a 'Retro' skin would be referred to as `Bob_Retro`.

For unique but generic variations of assets, `Variant` is a two digit number starting at `01`. For example, if there is an environment artist generating nondescript rocks, they would be named `Rock_01`, `Rock_02`, `Rock_03`, etc. Except for rare exceptions, there should be never a requirement of a three digit variant number. If there are more than 100 assets, there should be a consideration of organizing them with different base names or using multiple variant names.

Depending on how asset variants are made, their *variant names* can be chained together. For example, if there are flooring assets for an Arch Viz project, the base name should be `Flooring` with chained variants such as `Flooring_Marble_01`, `Flooring_Maple_01`, `Flooring_Tile_Squares_01`.

### Asset Name Modifiers

<!-- omit in toc -->
#### Most Common

| Asset Type              | Prefix     | Suffix     | Notes                            |
| ----------------------- | ---------- | ---------- | -------------------------------- |
| Material                | M_         |            |                                  |
| Shader (Normal)         | SH_        |            |                                  |
| Shader (Graph)          | SHG_       |            |                                  |
| Static Mesh             | SM_        |            |                                  |
| Skeletal Mesh           | SK_        |            |                                  |
| Texture                 | T_         | _?         | See [Textures](#textures)        |
| Particle System         | PS_        |            |                                  |
| Scene                   |            |            | See [Scenes](#scenes)            |
| Scriptable Object       |            |            | See [Scriptable Objects](#scriptable-objects) |

<!-- omit in toc -->
#### Animations 
| Asset Type           | Prefix | Suffix | Notes |
| -------------------- | ------ | ------ | ----- |
| Animation Clip       | A_     |        |       |
| Animation Controller | AC_    |        |       |
| Avatar Mask          | AM_    |        |       |
| Morph Target         | MT_    |        |       |

<!-- omit in toc -->
#### Artificial Intelligence

| Asset Type              | Prefix     | Suffix     | Notes                            |
| ----------------------- | ---------- | ---------- | -------------------------------- |
| AI Controller           | AIC_       |            |                                  |
| Behavior Tree           | BT_        |            |                                  |
| Blackboard              | BB_        |            |                                  |
| Decorator               | BTDecorator_ |          |                                  |
| Service                 | BTService_ |            |                                  |
| Task                    | BTTask_    |            |                                  |
| Environment Query       | EQS_       |            |                                  |
| EnvQueryContext         | EQS_       | Context    |                                  |

<!-- omit in toc -->
#### Prefabs

| Asset Type              | Prefix     | Suffix     | Notes                            |
| ----------------------- | ---------- | ---------- | -------------------------------- |
| Prefab                  |            | _PRE       |                                  |
| Prefab Variant          |            | _PRV       |                                  |

<!-- omit in toc -->
#### Materials
| Asset Type        | Prefix | Suffix | Notes |
| ----------------- | ------ | ------ | ----- |
| Material          | M_     |        |       |
| Material Instance | MI_    |        |       |
| Physical Material | PM_    |        |       |

<!-- omit in toc -->
#### Textures
| Asset Type              | Prefix     | Suffix     | Notes                            |
| ----------------------- | ---------- | ---------- | -------------------------------- |
| Texture                 | T_         |            |                                  |
| Texture (2D)            | T2D_       |            |                                  |
| Texture (2D) (Multiple) | T2D_       | _SS        | This shffix should be the last one. |
| Texture (Diffuse/Albedo/Base Color)| T_ | _D      |                                  |
| Texture (Normal)        | T_         | _N         |                                  |
| Texture (Roughness)     | T_         | _R         |                                  |
| Texture (Alpha/Opacity) | T_         | _A         |                                  |
| Texture (Ambient Occlusion) | T_     | _AO        |                                  |
| Texture (Bump)          | T_         | _B         |                                  |
| Texture (Emissive)      | T_         | _E         |                                  |
| Texture (Mask)          | T_         | _M         |                                  |
| Texture (Specular)      | T_         | _S         |                                  |
| Texture (Packed)        | T_         | _*         | See [packing](#texture-packing). |
| Texture Cube            | TC_        |            |                                  |
| Media Texture           | MT_        |            |                                  |
| Render Target           | RT_        |            |                                  |
| Cube Render Target      | RTC_       |            |                                  |
| Texture Light Profile   | TLP_       |            |                                  |

<!-- omit in toc -->
#### Tiles
| Asset Type        | Prefix | Suffix | Notes |
| ----------------- | ------ | ------ | ----- |
| Tileset           | TS_    |        |       |
| Tile Palette      | TP_    |        |       |


<!-- omit in toc -->
#### Texture Packing
It is common practice to pack multiple layers of texture data into one texture. An example of this is packing Emissive, Roughness, Ambient Occlusion together as the Red, Green, and Blue channels of a texture respectively. To determine the suffix, simply stack the given suffix letters from above together, e.g. `_ERO`.

> It is generally acceptable to include an Alpha/Opacity layer in your Diffuse/Albedo's alpha channel and as this is common practice, adding `A` to the `_D` suffix is optional.

Packing 4 channels of data into a texture (RGBA) is not recommended except for an Alpha/Opacity mask in the Diffuse/Albedo's alpha channel as a texture with an alpha channel incurs more overhead than one without.

<!-- omit in toc -->
#### Miscellaneous

| Asset Type                      | Prefix | Suffix | Notes |
| ------------------------------- | ------ | ------ | ----- |
| Universal Render Pipeline Asset | URP_   |        |       |
| Post Process Volume Profile     | PP_    |        |       |
| User Interface                  | UI_    |        |       |

<!-- omit in toc -->
#### Physics

| Asset Type        | Prefix | Suffix | Notes |
| ----------------- | ------ | ------ | ----- |
| Physical Material | PM_    |        |       |

<!-- omit in toc -->
#### Audio

| Asset Type     | Prefix | Suffix | Notes                                                        |
| -------------- | ------ | ------ | ------------------------------------------------------------ |
| Audio Clip     | A_     |        |                                                              |
| Audio Mixer    | MIX_   |        |                                                              |
| Dialogue Voice | DV_    |        |                                                              |
| Audio Class    |        |        | No prefix/suffix. Should be put in a folder called AudioClasses |

<!-- omit in toc -->
#### User Interface
| Asset Type       | Prefix | Suffix | Notes |
| ---------------- | ------ | ------ | ----- |
| Font             | Font_  |        |       |
| Font (Text Mesh Pro) | Font_  | _TMP    |       |
| Texture (Sprite) | T_     | _GUI   |       |

<!-- omit in toc -->
#### Effects
| Asset Type      | Prefix | Suffix | Notes |
| --------------- | ------ | ------ | ----- |
| Particle System | PS_    |        |       |

---

# Scenes

| Scene type              | Prefix     | Suffix     | Notes                            |
| ----------------------- | ---------- | ---------- | -------------------------------- |
| Level / Scene           |            |            | [Should be in a folder called Levels.][p-roganization-levels] e.g. `Levels/A4_C17_Parking_Garage.unity` |
| Level (Persistent)      |            | _P         |                                  |
| Level (Audio)           |            | _Audio     |                                  |
| Level (Lighting)        |            | _Lighting  |                                  |
| Level (Geometry)        |            | _Geo       |                                  |
| Level (Gameplay)        |            | _Gameplay  |                                  |

---

# Scriptable Objects

<!-- look on professions/buildings data and adjust -->

| Scriptable Object | Prefix | Suffix | Notes |
| ----------------- | ------ | ------ | ----- |
| Entity data       | SO_    | _Data  |       |
| Entity properties | SO_    | _Prop  |       |
| Cheat             | SO_    | _Cheat |       |

---

# Scene objects

Scene objects should be [properly organized][p-organization-scene-objects]

Abstract to its organization, scene objects should use **Pascal Case** standard. Nothing special, until the object need's to fullfill a special role.

| Scene Object      | Prefix | Suffix | Notes |
| ----------------- | ------ | ------ | ----- |
| ex. Managers      | @      |        | Empty objects that are only containers for scripts |
| ex. Environemnt   | -----  | -----  | Empty objects that help to divide scene hierarchy |
| _Dynamic          | _      |        | Object that stores GameObjects instantiated in runtime |

---

# Object tags

No format yet, update when there will be tags implemented.

--- 
Documentation is based on: https://github.com/justinwasilenko/Unity-Style-Guide

<!-- Links -->
[p-organization-namespaces]: Pages/Main/Project-Organization#class-namespaces
[p-organization-scene-objects]: Pages/Main/Project-Organization#scene-organization
[p-roganization-levels]: Pages/Main/Project-Organization#all-scene-files-belong-in-a-folder-called-levels
[verb-rule]: #all-functions-should-be-verbs