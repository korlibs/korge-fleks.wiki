Asset handling in Korge-fleks is plitted in two parts:

  - Asset pre-processing via Gradle-plugin
  - Asset store for in game access

Here we discuss the _Asset Pre-processing_ part.

Asset pre-processing in Korge-Fleks is configured within the `korgeFleks { ... }` lambda in your `build.gradle.kts`
file. This section defines how various assets are automatically converted, optimized, and packaged for your game.

# Overview

The `korgeFleks` block is the main configuration entry point where you:

- Set external tool paths (like Aseprite)
- Define asset groups and processing rules
- Configure texture atlas settings
- Import images, animations, tilesets, and level maps

A typical list of Gradle tasks will be created which will look like the followng:

```
@korge assets
    commonAssets
    world1LevelMapAssets    ("LevelMapAssets" created from <WORLD>="world1")
    world1CommonAssets      (1st "ClusterAssets" created from <WORLD>="world1" and <CLUSTER>="Common")
    world1IntroAssets       (2nd "ClusterAssets" created from <WORLD>="world1" and <CLUSTER>="Intro")
    [...]
    world2LevelMapAssets    (creation analog to above)
    world2CommonAssets
    world2FirstSectionAssets
    [...]
```

`commonAssets` is configured as described in section _2. Common Asset Block_.
Assets which are added in this block are ment to be used throughout the whole game life cycle.

The gradle tasks after `commonAssets` are ment to be used per "game world". The game world is
specified by its name `<WORLD>`. Also, assets can be divided into sections (so called clusters) by
giving it a cluster name `<CLUSTER>`.

`<WORLD>LevelMapAssets` is configured as described in section _3. World Level Map Assets Block_.

`<WORLD>LevelMapAssets` is created once per "world". It specifies the LDtk level map file and configuration
related to the level maps.

`<WORLD><CLUSTER>Assets` are configured as described in section _4. World Cluster Assets Block_.

With the cluster concept it is possible to split assets for a world (--> `<WOLRD>`) into parts (--> `<CLUSTER>`) and load them on demand
automatically as the player progresses through the world level map.

# Core Configuration Structure

## 1. KorgeFleks Extension

To set up assets for a Korge-fleks game project you need to use the `korgeFleks { ... }` gradle extension in your `build.gradle.kts`.

```Kotlin
korgeFleks {
    asepriteExe = "C:/Tools/Aseprite/Aseprite.exe"

    [...]
}
```

Property `asepriteExe` specifies the path to the Aseprite executable, used to export `.ase` files into images and metadata.

## 2. Common Assets Block

This lambda block defines assets shared across the game, such as common images, animations, nine-patch images and
pixel fonts. The life time of these assets are typically throughout the whole game.

```Kotlin
korgeFleks {
    [...]

    commonAssets("art/ase/common") {
        atlasWidth = 512
        atlasHeight = 512
        simplifyJson = false

        [...]
    }

    [...]
}
```

Parameters:
- `commonAssets("art/ase/common")` - Defines a common assets group with a source directory path relative to the
  project root folder
- `atlasWidth = 512` / `atlasHeight = 512` - Sets the texture atlas dimensions for combining multiple images; default
  is `2048 / 2048`
- `simplifyJson = false` - Preserves readable (non-minified) JSON output for debugging and inspection; default is
  `true`

### Asset Types in Common Block

The following are examples of adding assets in `commonAssets(...)` Lambda block.

#### Images & Animations from Aseprite

```Kotlin
    addImageAse("player_jobe.ase", "export", listOf("legs_stand", "body_fall_attack", ...), "player_jobe")
```
Parameters:
- `"player_jobe.ase"` - Source Aseprite file which is found under `art/ase/common` from the project root
- `"export"` - Tag filter (exports only frames with this tag)
- `listOf(...)` - List of specific frame/animation names to extract
- `"player_jobe"` - Output asset ID for game code reference

Check the different overloaded `addImageAse(...)` functions which allow to export single images with no
animation to multiple images from different `tags` and `layers` of an Aseprite file.

#### Nine-Patch Images (for scalable UI)

```Kotlin
    addNinePatchImageAse("menu_button.ase", "menu_button")
```

Parameter:
- `"menu_button.ase"` - Source Aseprite file
- `"menu_button"` - Output asset ID for game code reference

Exports scalable UI elements that preserve corners while stretching edges/center.

#### Pixel Fonts

```Kotlin
    addPixelFont("m5x7_outline.fnt")
```

- `"m5x7_outline.fnt"` - Source font file

Imports bitmap font files (.fnt format) into the texture atlas. The font can be accessed by its file name
`m5x7_outline` (asset ID) from the Asset store in the game code.

## 3. World Level Map Assets Block

This lambda block sets up and loads a world level map from a LDtk file.
It defines which tilesets are used per cluster with `tileSetsPerCluster()` in this world map.
These tileset names must match the tileset names added in `worldClusterAssets { ... }` lambda block.
The LDtk world level map is divided into world chunks. In LDtk this is technically achieved by one level map per chunk.

```Kotlin
korgeFleks {
    [...]

    worldLevelMapAssets(worldName = "world_1", path = "art/ldtk/world_1") {
        simplifyJson = false
        [...]
    }

    [...]
}
```
Parameters:
- `worldName = "world_1"` - Identifier for this world's level maps
- `path = "art/ldtk/world_1"` - Source directory for files which are added in this lambda

### Asset Types in World Level map Asset Block

The following two functions are neede to configure assets in `worldLevelMapAssets(...)` lambda block correctly.

#### LDtk Level Map File

```Kotlin
    addLevelMapLdtkFile("world_1.ldtk")
```
Imports a LDtk world level map file. This file needs to follow specific rules for "world" and "level" configuration.
That is described in a dedicated section _Level map setup in LDtk_ of this wiki.

#### Tile Sets Per Cluster

```Kotlin
    tileSetsPerCluster(clusterName = "common", "tileset_planet_background", "tileset_planet_foreground")
```

Associates tile set assets with cluster groups. This mapping needs to match the config for tile sets in below _World Cluster Asset Block_.

## 4. World Cluster Assets Block

This lambda block configures assets for a specific cluster within a world (e.g., an level area or section).
Here you typically add parallax images, cluster-specific images, and tilesets.

```Kotlin
korgeFleks {
    [...]

    worldClusterAssets(worldName = "world_1", clusterName = "common", path = "art") {
        simplifyJson = false

        [...]
    }

    [...]
}
```

Parameters:

- `worldName = "world_1"` - References the world defined above
- `clusterName = "common"` - Logical grouping of related assets - here _common_ means that this asset cluster is used throughout all/most of the world level chunks
- `path = "art"` - Base asset directory for this cluster

### Asset Types in World Cluster Asset Block

Here all asset types from _Common Block_ can be used:
- [Images & Animations from Aseprite](https://github.com/korlibs/korge-fleks/wiki/Asset-Pre%E2%80%90processing#images--animations-from-aseprite)
- [Nine-Patch Images (for scalable UI)](https://github.com/korlibs/korge-fleks/wiki/Asset-Pre%E2%80%90processing#nine-patch-images-for-scalable-ui)
- [Pixel Fonts](https://github.com/korlibs/korge-fleks/wiki/Asset-Pre%E2%80%90processing#pixel-fonts)

Additionally to the list above the following asset types can be also added in this asset cluster:

#### Tile Set Images

```Kotlin
    addTilesetImagePng("ldtk/world_1/common/tileset_planet_background.png")
```

Imports PNG tile sets referenced with _Tile Sets Per Cluster_ in _3. World Level Map Assets Block_.

Parameter:

- "ldtk/world_1/common/tileset_planet_background.png" - The path to the PNG file relative to the path specified
  in `worldClusterAssets(...)`, thus, the full path in this example will be `art/ldtk/world1/...`

#### Parallax Backgrounds

```Kotlin
    addParallaxImageAse("ase/world_1/common/parallax_background.ase",
        ParallaxInfo(
            name = "intro_background",
            mode = HORIZONTAL_PLANE,
            offsetY = -42,
            backgroundLayers = listOf(
                ParallaxLayerInfo(name = "sky", repeatX = true),
                ParallaxLayerInfo(name = "clouds_mountains", repeatX = true, speedFactor = 0.02f)
            ),
            foregroundLayers = listOf(
                ParallaxLayerInfo(name = "clouds_layer1", repeatX = true, speedFactor = 0.03f, selfSpeedX = -0.015f)
            )
        )
    )
```

Parallax Info Configuration:

- `name` - Asset identifier
- `mode = HORIZONTAL_PLANE` - Parallax effect direction
- `offsetY = -42` - Vertical offset for alignment of global position
- `repeatX = true` - Tiles horizontally for continuous scrolling
- `speedFactor` - Relative scroll speed to the level map (lower = further away)
- `selfSpeedX` - Independent layer scoll speed

For more in-depth explanation of the parallax configuration check the separate _Parallax Effect_ section in this wiki.

#### Tile Map LDtk files

```Kotlin
    addTileMapLDtkFile("ldtk/world_1/intro/intro.ldtk", "starry_sky")
```

Parameters:
- `"ldtk/world_1/intro/intro.ldtk"` - relative path to the ldtk file from which the tile map object is created
- `"starry_sky"` - the name of the level from which the tile map is created 

The tile map object is built up from stacked tiles. It can be used in the same way as a plain image or texture.
It is not ment to build up a level map which collisions. For that the `addLevelMapLdtkFile(...)` function in
`worldLevelMapAssets` lambda block should be used.

# Workflow Summary

The asset pre-processing pipeline:

1. Input: Raw asset files (`.ase`, `.png`, `.ldtk`, `.fnt`)
2. Processing:
   - Aseprite files are exported to individual frames
   - Images are packed into texture atlases
   - Metadata (animations, tilesets) is generated
3. Output: Optimized atlases, JSON metadata, and game-ready asset files

# Dependencies

Some notes which should be checked so that the asset config is correctly set up.

- Tilesets referenced in `worldLevelMapAssets` via `tileSetsPerCluster(...)` must be added as tilesets in
  the corresponding `worldClusterAssets`.
- Parallax layers for the whole world should be added to one `worldClusterAssets` with name "common". This Cluster is then
  used throughout the whole world level maps.
- The order matters: define `commonAssets` first, then `worldLevelMapAssets`, and finally all
  `worldClusterAssets` for that world to ensure all dependencies are resolved.
- Do not add any lambda block twice or multiple times since the outcome is unpredicted. I.e. add `commonAssets`,
  `worldLevelMapAssets` for a world and `worldClusterAssets` for a world and cluster name combination
  only once.
