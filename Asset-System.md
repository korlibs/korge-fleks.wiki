# Asset System

- Splitted in two parts:
  - Asset pre-processing via Gradle-plugin
  - Asset store for in game access

## Asset Pre-processing

- Implemented as Gradle-plugin in Korge main repository
- DSL for setting up asset loading

## Asset Store

- Responsible for loading and storing actual assets like graphics, level maps, sounds, etc.
- Automatic loading of assets depending of position in world level map

[under construction]

## Imlementation Details

### Paralax data

We want to be able to control independent layers and the 2.5 D parallax plane individually. Therefore we have one section for saving parallax layer textures and anothere section for saving data for the parallax plane:

#### parallaxLayers

#### parallaxPlanes


