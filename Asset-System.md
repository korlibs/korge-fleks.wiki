# Asset System

- Splitted in two parts:
  - Asset pre-processing via Gradle-plugin
  - Asset store for in game access

## Asset Pre-processing

Asset pre-processing in KorGE-Fleks is configured within the korgeFleks { ... } lambda in your `build.gradle.kts`
file. This section defines how various assets are automatically converted, optimized, and packaged for your game.

### Overview

The `korgeFleks` block is the main configuration entry point where you:

- Set external tool paths (like Aseprite)
- Define asset groups and processing rules
- Configure texture atlas settings
- Import images, animations, tilesets, and level maps

### Core Configuration Structure

#### 1. External Tool Configuration

```Kotlin
korgeFleks {
    asepriteExe = "C:/Tools/Aseprite/Aseprite.exe"

    [...]
}
```

Specifies the path to the Aseprite executable, used to export `.ase` (Aseprite) files into images and metadata.

#### 2. Common Assets Block

```Kotlin
korgeFleks {
    [...]

    commonAssets("art/ase/common") {
        atlasWidth = 512
        atlasHeight = 512
        simplifyJson = true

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
- `simplifyJson = true` - Preserves readable (non-minified) JSON output for debugging and inspection; default is
  `false`

##### Asset Types in Common Block

The following are examples of adding assets in `commonAssets(...)` Lambda block.

###### Images & Animations from Aseprite

```Kotlin
    addImageAse("player_jobe.ase", "export", listOf("legs_stand", "body_fall_attack", ...), "player_jobe")
```

- `"player_jobe.ase"` - Source Aseprite file which is found under `art/ase/common` from the project root
- `"export"` - Tag filter (exports only frames with this tag)
- `listOf(...)` - List of specific frame/animation names to extract
- `"player_jobe"` - Output asset ID for game code reference

Check the different overloaded `addImageAse(...)` functions which allow to export single images with no
animation to multiple images from different `tags` and `layers` of an Aseprite file.

###### Nine-Patch Images (for scalable UI)

```Kotlin
    addNinePatchImageAse("menu_button.ase", "menu_button")
```

- `"menu_button.ase"` - Source Aseprite file
- `"menu_button"` - Output asset ID for game code reference

Exports scalable UI elements that preserve corners while stretching edges/center.

###### Pixel Fonts

```Kotlin
    addPixelFont("m5x7_outline.fnt")
```

- `"m5x7_outline.fnt"` - Source font file

Imports bitmap font files (.fnt format) into the texture atlas. The font can be accessed by its file name
`m5x7_outline` (asset ID) from the Asset store in the game code.


[...]

### Workflow Summary

The asset pre-processing pipeline:

1. Input: Raw asset files (`.ase`, `.png`, `.ldtk`, `.fnt`)
2. Processing:
   - Aseprite files are exported to individual frames
   - Images are packed into texture atlases
   - Metadata (animations, tilesets) is generated
3. Output: Optimized atlases, JSON metadata, and game-ready asset files

## Asset Store

- Responsible for loading and storing actual assets like graphics, level maps, sounds, etc.
- Automatic loading of assets depending of position in world level map

[under construction]

## Imlementation Details

### Paralax data

We want to be able to control independent layers and the 2.5 D parallax plane individually. Therefore we have one section for saving parallax layer textures and anothere section for saving data for the parallax plane:

#### parallaxLayers

#### parallaxPlanes


