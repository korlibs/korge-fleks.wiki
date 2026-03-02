Asset handling in Korge-fleks is splitted in two parts:
  - Asset pre-processing via Gradle-plugin
  - Asset store for in game access

Here we discuss the _Asset Store_ part.

Asset store is
- responsible for loading and storing actual assets like graphics, level maps, sounds, etc.
- automatic loading of assets depending of position in world level map

[...]

## Implementation Details

### Paralax Data

We want to be able to control independent layers and the 2.5 D parallax plane individually. Therefore we have one section for saving parallax layer textures and anothere section for saving data for the parallax plane:

#### parallaxLayers

[...]

#### parallaxPlanes

[...]

to be continued...