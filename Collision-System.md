# Comprehensive Technical Documentation: `CollisionSystem`

## 1. System Overview & Purpose

The [`CollisionSystem`](file:///C:/Users/jobe/devel/jobesLegacyGame/korge-fleks/src/commonMain/kotlin/korlibs/korge/fleks/systems/collision/CollisionSystem.kt) is an Fleks ECS `IteratingSystem` running on a fixed 60 Hz tick (`interval = Fixed(1/60f)`). It handles continuous grid-based collision detection, response, and spatial alignment for game entities.

### Core Architectural Goals:
1. **Continuous Collision Detection (CCD) via Movement Sub-Stepping**: Eliminates **tunneling** (fast-moving objects passing through thin $16\text{px}$ tiles without detection) by cutting frame displacement into smaller sub-steps.
2. **Multi-Point Bounding-Box Edge Sampling**: Ensures colliders larger than a single tile (e.g. $16 \times 32\text{px}$ or $48 \times 16\text{px}$) sample obstacles along their entire leading edges in steps of $16\text{px}$ (`gridSize`) so narrow middle tiles are never missed.
3. **Exact Entry-Order Priority for Diagonal Collisions**: When a diagonal movement crosses horizontal and vertical tile borders simultaneously, entry distances are calculated to resolve whichever boundary was crossed first along the movement vector.
4. **Exact Proportional Ratio Resolution**: Repositioning snaps the entity precisely $0.001\text{px}$ outside the obstacle cell while scaling orthogonal motion by the exact travel ratio ($\text{xRatio}$ or $\text{yRatio}$) prior to impact.

---

## 2. Inputs & Data Structures

```mermaid
classDiagram
    class CollisionSystem {
        +onTickEntity(entity: Entity)
        -checkCollision(...)
        -resolveCollisionHorizontally(...)
        -resolveCollisionVertically(...)
        -checkPlayfieldBoundaries(...)
    }

    class PositionComponent {
        +Float x
        +Float y
        +Float offsetX
        +Float offsetY
    }

    class MotionComponent {
        +Float velocityX
        +Float velocityY
    }

    class CollisionComponent {
        +CollisionRect rect
        +Boolean right
        +Boolean left
        +Boolean isGrounded
        +Boolean isCollidingAbove
    }

    class WorldMapData {
        +Float tileSize
        +Boolean hasCollision(cx, cy)
    }

    class LifeCycleComponent {
        +Int healthCounter
    }

    class DebugCollisionShapes {
        +List ratioPositionsX
        +List ratioPositionsY
        +List gridCells
    }

    CollisionSystem --> PositionComponent : reads/updates pivot (x, y)
    CollisionSystem --> MotionComponent : reads velocity, zeroes on impact
    CollisionSystem --> CollisionComponent : reads rect, updates flags
    CollisionSystem --> WorldMapData : tile lookup hasCollision(cx, cy)
    CollisionSystem --> LifeCycleComponent : sets healthCounter = 0 on impact
    CollisionSystem --> DebugCollisionShapes : logs debug points/cells
```

### Component Inputs:
* **[`PositionComponent`](file:///C:/Users/jobe/devel/jobesLegacyGame/korge-fleks/src/commonMain/kotlin/korlibs/korge/fleks/components/Position.kt)**:
  * `x`, `y`: World coordinates of the entity pivot point.
  * `offsetX`, `offsetY`: Additional rendering and alignment offsets.
* **[`MotionComponent`](file:///C:/Users/jobe/devel/jobesLegacyGame/korge-fleks/src/commonMain/kotlin/korlibs/korge/fleks/components/Motion.kt)**:
  * `velocityX`, `velocityY`: Velocity in pixels per second. Note: Screen Y-axis is inverted ($+y$ moves downward).
* **[`CollisionComponent`](file:///C:/Users/jobe/devel/jobesLegacyGame/korge-fleks/src/commonMain/kotlin/korlibs/korge/fleks/components/Collision.kt)**:
  * `rect`: Bounding box relative to pivot (`x`, `y`, `width`, `height`).
  * State Flags: `right`, `left`, `isGrounded`, `isCollidingAbove`. Reset prior to processing active movement steps.
* **[`LifeCycleComponent`](file:///C:/Users/jobe/devel/jobesLegacyGame/korge-fleks/src/commonMain/kotlin/korlibs/korge/fleks/components/LifeCycle.kt)** *(Optional)*:
  * `healthCounter`: Modified on impact (e.g., set to `0` for projectiles to mark them for destruction in the subsequent frame).
* **`worldMapData`**:
  * `tileSize`: $16.0\text{px}$ grid cell dimension.
  * `hasCollision(cx, cy)`: Returns `true` if grid coordinate $(\text{cx}, \text{cy})$ contains a solid tile.
* **`DebugCollisionShapes`** *(Optional)*:
  * Visualizes probe points (`ratioPositionsX`, `ratioPositionsY`) and target tile bounds (`gridCells`).

---

## 3. Detailed Computational Workflow

### Step 1: Integrated Frame Displacement Calculation
At the start of `onTickEntity`, total frame displacement is calculated from velocity and frame time (`deltaTime`):
$$\text{overallMovementX} = \text{velocityX} \times \text{deltaTime}$$
$$\text{overallMovementY} = \text{velocityY} \times \text{deltaTime}$$

---

### Step 2: Movement Sub-Stepping (`getCollisionSteps` & `processCollisionSteps`)

#### Why Movement is Cut into Smaller Steps:
If an entity moves $48\text{px}$ in a single frame across $16\text{px}$ tiles, checking only the final moved position would allow the entity to jump completely over a $16\text{px}$ wall tile (**tunneling**).

#### Calculation:
1. `stepSize` is determined by the minimum dimension between the collider dimensions and the grid tile size:
   $$\text{stepSize} = \min(\min(\text{collisionRect.width}, \text{collisionRect.height}), \text{gridSize})$$
2. The number of sub-steps required is:
   $$\text{steps} = \left\lceil \frac{\max(|\text{overallMovementX}|, |\text{overallMovementY}|)}{\text{stepSize}} \right\rceil$$
3. `processCollisionSteps` executes a loop for `steps` iterations. On each iteration, movement is clamped to at most $\pm 16\text{px}$ ($1\text{ tile}$ max per sub-step):
   $$\text{movementX} = \begin{cases} \min(\text{overallMovementX}, 16f) & \text{if } \text{overallMovementX} > 0 \\ \max(\text{overallMovementX}, -16f) & \text{otherwise} \end{cases}$$

#### Configurable Sub-Step Halting Behavior:
* **Projectiles (Shoots)**: Halts sub-step execution immediately upon the first collision (`isColliding == true`). Projectiles impact and are destroyed on the next tick, so remaining sub-steps are irrelevant.
* **Player / Moving Characters**: Sub-step execution must **continue** through remaining sub-steps. Even if horizontal movement hits a wall in step 1, vertical movement (e.g. falling or jumping) must continue processing across remaining sub-steps so the character slides smoothly along the wall.

---

### Step 3: Edge Check Point Sampling in Steps of 16 (`gridSize`)

#### Why Bounding-Box Edge Probing is Sampled Every 16 Units:
A character or platform collider may be $16 \times 32\text{px}$ or $48 \times 16\text{px}$. If collision points were checked only at the 4 outer corners:
- A $16 \times 16\text{px}$ obstacle tile positioned in the middle of a $48\text{px}$ wide character box would pass between the corners without triggering a collision.

#### Sampling Method:
1. Determines the longest bounding box dimension:
   $$\text{longEdge} = \max(\text{collisionRect.width}, \text{collisionRect.height})$$
   $$\text{edgeSteps} = \left\lceil \frac{\text{longEdge}}{\text{gridSize}} \right\rceil$$
2. Iterates `for (i in 0..edgeSteps)`:
   - **Horizontal Edge Probe**: Samples the leading vertical edge (left or right) at $y$-positions spaced by `gridSize` ($16\text{px}$) from top to bottom.
   - **Vertical Edge Probe**: Samples the leading horizontal edge (top or bottom) at $x$-positions spaced by `gridSize` ($16\text{px}$) from left to right.
3. Maps each sampled coordinate to tile grid indices:
   $$\text{cx} = \left\lfloor \frac{x}{\text{gridSize}} \right\rfloor, \quad \text{cy} = \left\lfloor \frac{y}{\text{gridSize}} \right\rfloor$$
4. Calls `worldMapData.hasCollision(cx, cy)`.

---

### Step 4: Probing Collision Candidates (`checkCollision`)

1. Calculates candidate bounding box edges after applying current sub-step movement `(movementX, movementY)`:
   - $x_{\text{PosMovedLeft}} = \text{x} + \text{offsetX} + \text{rect.x} + \text{movementX}$
   - $x_{\text{PosMovedRight}} = x_{\text{PosMovedLeft}} + \text{rect.width}$
   - $y_{\text{PosMovedTop}} = \text{y} + \text{offsetY} + \text{rect.y} + \text{movementY}$
   - $y_{\text{PosMovedBottom}} = y_{\text{PosMovedTop}} + \text{rect.height}$
2. Probes horizontal candidate cell $(\text{cxMovedStepHor}, \text{cyMovedStepHor})$ and vertical candidate cell $(\text{cxMovedStepVer}, \text{cyMovedStepVer})$.

---

### Step 5: Collision Priority & Resolution Logic

```mermaid
flowchart TD
    A["Sample Probe Points"] --> B{"Collision Status?"}
    B -- "isCollidingHor ONLY" --> C["resolveCollisionHorizontally()"]
    B -- "isCollidingVer ONLY" --> D["resolveCollisionVertically()"]
    B -- "BOTH Colliding" --> E["Calculate Entry Distances\nxDistance vs yDistance"]
    E --> F{"xDistance > yDistance?"}
    F -- Yes --> C
    F -- No --> D
    B -- "NEITHER" --> G["No Collision"]
```

#### Axis Selection for Diagonal Collisions:
When both `isCollidingHor` and `isCollidingVer` are `true`:
1. Calculates entry distance inside candidate cells:
   - Rightward movement: $x_{\text{Distance}} = x_{\text{PosMovedStepHor}} - (\text{cxMovedStepHor} \times \text{gridSize})$
   - Leftward movement: $x_{\text{Distance}} = ((\text{cxMovedStepHor} + 1) \times \text{gridSize}) - x_{\text{PosMovedStepHor}}$
   - Downward movement: $y_{\text{Distance}} = y_{\text{PosMovedStepHor}} - (\text{cyMovedStepHor} \times \text{gridSize})$
   - Upward movement: $y_{\text{Distance}} = ((\text{cyMovedStepHor} + 1) \times \text{gridSize}) - y_{\text{PosMovedStepHor}}$
2. **First-Crossed Border Resolution**:
   If $x_{\text{Distance}} > y_{\text{Distance}}$, the horizontal tile border was crossed earlier along the motion vector, so horizontal collision is resolved first. Otherwise, vertical collision is resolved first.

---

### Step 6: Exact Resolution Math & Positional Correction

#### Horizontal Resolution (`resolveCollisionHorizontally`):
1. **Motion Stop**: Sets `velocityX = 0f`, `velocityY = 0f` (for projectile objects).
2. **Positional Snapping**:
   - Moving Right ($\text{xMovement} > 0$):
     $$\text{position.x} = (\text{cxCell} \times \text{gridSize}) - 0.001f - (\text{rect.x} + \text{rect.width})$$
     Sets `collisionComponent.right = true`.
   - Moving Left ($\text{xMovement} < 0$):
     $$\text{position.x} = ((\text{cxCell} + 1) \times \text{gridSize}) + 0.001f + \text{rect.x}$$
     Sets `collisionComponent.left = true`.
3. **Proportional Orthogonal Adjustment**:
   $$\text{xRatio} = \frac{\text{xDistance}}{\text{xMovement}}$$
   $$\text{position.y} += \text{yMovement} \times \text{xRatio}$$
   *Purpose*: Scale vertical motion by the exact fraction ($\text{xRatio}$) of horizontal distance traveled before impacting the wall.

#### Vertical Resolution (`resolveCollisionVertically`):
1. **Motion Stop**: Sets `velocityX = 0f`, `velocityY = 0f`.
2. **Positional Snapping**:
   - Moving Down ($\text{yMovement} > 0$):
     $$\text{position.y} = (\text{cyCell} \times \text{gridSize}) - 0.001f - (\text{rect.y} + \text{rect.height})$$
     Sets `collisionComponent.isGrounded = true`.
   - Moving Up ($\text{yMovement} < 0$):
     $$\text{position.y} = ((\text{cyCell} + 1) \times \text{gridSize}) + 0.001f + \text{rect.y}$$
     Sets `collisionComponent.isCollidingAbove = true`.
3. **Proportional Orthogonal Adjustment**:
   $$\text{yRatio} = \frac{\text{yDistance}}{\text{yMovement}}$$
   $$\text{position.x} += \text{xMovement} \times \text{yRatio}$$

---

### Step 7: Impact Reaction & Playfield Clamping
- If `isColliding == true`, `LifeCycleComponent.healthCounter` is set to `0` (destroying projectile entities on the next frame).
- Velocity values smaller than $0.0005f$ are zeroed out.
- `checkPlayfieldBoundaries()` keeps entity positions strictly within level boundaries ($16\text{px}$ guard margin).
