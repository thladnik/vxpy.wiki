# Creating visuals

Visuals are a way to define what's being shown on a display device, like a computer or a video projector screen, during an experiment. 
All visuals should inherit directly from one of the a subclasses of `AbstractVisual` in `mappapp.core.visual`. Subclasses of `AbstractVisual` should define a [visual map](https://github.com/thladnik/MappApp/wiki/Creating-a-visual-map-class), that is, a transformation of a 2d or 3d model. 

The following visual maps are currently available:
* `PlanarVisual`: visual stimuli which are displayed directly on a flat surface, like a computer monitor, RPi screen, projection screen, etc...
* `SphericalVisual`: visual stimuli which are displayed on the 4-way projection system

## Example: creating a moving grating stimulus

### On a flat surface (e.g. projection from below onto petridish)

### On a spherical surface (here using the 4-way projection optics)
