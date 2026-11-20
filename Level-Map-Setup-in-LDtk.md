# World

# Level

# Layer

## Collision information

- The LDtk file must contain an enum with name `collisionConfig`. It contains collision tiles for cells which affects the player object by colliding with static cells.
- An "empty" collision tile does not need to be specified, because it is internally assumed to be the first (element: `0`) of the collision list.
- Each tileset in LDtk which contains tiles which static collision needs to have `collisionConfig` enum assigned in "Enum for tile marking".


...

World section

For the World setup in LDtk it is crucial to set the grid vania and level size to the same "area size".
- Set _Gridvania grid size_ to `1024`x`1024` and _Default "new level" size_ to `1024`x`1024`.
