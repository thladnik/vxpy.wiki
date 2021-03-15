# Creating visuals

Visuals are a way to define what's being shown on a display device, like a computer or a video projector screen, during an experiment. 
All visuals should inherit directly from one of the a subclasses of `AbstractVisual` in `mappapp.core.visual`. Subclasses of `AbstractVisual` should define a [visual map](https://github.com/thladnik/MappApp/wiki/Creating-a-visual-map-class), that is, a transformation of a 2d or 3d model. 

The following visual maps are currently available:
* `PlanarVisual`: visual stimuli which are displayed directly on a flat surface, like a computer monitor, RPi screen, projection screen, etc...
* `SphericalVisual`: visual stimuli which are displayed on the 4-way projection system

## Example: creating a moving grating stimulus

### On a flat surface (e.g. projection from below onto petridish)

All visuals need to implement the `__init__` and `render` method. The constructor has to initialize the parent class (`PlanarVisual`, `SphericalVisual`, ...) and pass all positional arguments to it. It should also pass all keyword arguments (params) to the `update` method Additionally, all visual classes are expected to define a parameters dictionary.

```python
class BlackAndWhiteGrating(PlanarVisual):
    description = 'Black and white contrast grating stimulus displayed on a flat surface'  # optional

    parameters = {}

    interface = []  # optional

    def __init__(self, *args, **params):
        PlanarVisual.__init__(self, *args)

        self.update(**params)


    def render(self, frame_time):
        """This function is called at least once for every new rendered frame"""

```

The `__init__` method is used to build the visual.

The `render` method is called once every frame and contains all code needed to render the visual stimulus

### On a spherical surface (here using the 4-way projection optics)
