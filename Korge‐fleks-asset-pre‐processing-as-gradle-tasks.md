To set up assets for a korge-fleks game project using the `korgeFleks` extension in your `build.gradle.kts`, follow this sequence:

## commonAssets:

Define assets shared across the game, such as common images, animations, nine-patch images and pixel fonts.

- Define the asset directory.
- Add images/animations with `addImageAse`, nine-patch images with `addNinePatchImageAse` and fonts with `addPixelFont`.
- The life time of these assets are typically throughout the whole game.

## worldLevelMapAssets:

Set up and load a world level map from a LDtk file.

- Specify the LDtk file path and world number.
- Define which tilesets are used per cluster with `tileSetsPerCluster` in this world map.
- These tileset names should match the tileset names added in `worldClusterAssets`.
- The world level map is typically divided into world chunks. In LDtk this is technically achieved by one level map per chunk.

## worldClusterAssets:

Configure assets for a specific cluster within a world (e.g., an level area or section).

- Set the asset directory, world number, and cluster name.
- Add parallax images, cluster-specific images, and tilesets.
- Parallax layers and tilesets here can reference images defined in commonAssets or be unique to the cluster.

## Dependencies between config lines:

- Tilesets referenced in `worldLevelMapAssets` via `tileSetsPerCluster` must be added as tilesets in the corresponding `worldClusterAssets`.
- Parallax layers for the whole world should be added to one `worldClusterAssets` with name "common".
- The order matters: define commonAssets first, then worldLevelMapAssets, and finally worldClusterAssets to ensure all dependencies are resolved.

This structure ensures assets are organized, reusable, and correctly referenced throughout your korge-fleks game project.
