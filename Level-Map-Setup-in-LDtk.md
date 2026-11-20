# World

# Level

# Layer

## Collision information

- The LDtk file must contain an enum with name `collisionConfig`. It contains collision tiles for cells which affects the player object by colliding with static cells.
- An "empty" collision tile does not need to be specified, because it is internally assumed to be the first (element: `0`) of the collision list.
- Each tileset in LDtk which contains tiles which static collision needs to have `collisionConfig` enum assigned in "Enum for tile marking".
- Once when the order of collision tiles is specified in the project enum section of LDtk for `collisionConfig` it cannot be changed anymore. The reason is that on loading the collision info from the LDtk file in the Korge Gradle plugin `Korge-fleks` the name of a custom data in the tile set is mapped to an integer number.

### Saving collision info

- The collision info needs to be saved into the first tile of a stacked tile list for each cell.
- The collision info of the top most tile will define the final collison of the cell.

...

World section

For the World setup in LDtk it is crucial to set the grid vania and level size to the same "area size".
- Set _Gridvania grid size_ to `1024`x`1024` and _Default "new level" size_ to `1024`x`1024`.
