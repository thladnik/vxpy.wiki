# Creating visuals

Visuals are a way to define what's being shown on a display device, like a computer or a video projector screen, during an experiment. 
All visuals should inherit directly from one of the a subclasses of `AbstractVisual` in `mappapp.core.visual`. Subclasses of `AbstractVisual` should define a [visual map](https://github.com/thladnik/MappApp/wiki/Creating-a-visual-map-class), that is, a transformation of a 2d or 3d model. 

The following visual maps are currently available:
* `PlanarVisual`: visual stimuli which are displayed directly on a flat surface, like a computer monitor, RPi screen, projection screen, etc...
* `SphericalVisual`: visual stimuli which are displayed on the 4-way projection system

## Example: creating a moving grating stimulus

### On a flat surface (e.g. projection from below onto petridish)

All visuals need to implement only the constructor method `__init__` and the `render` method. 

The constructor has to initialize the appropriate parent class (`PlanarVisual`, `SphericalVisual`, ...) and pass all positional arguments to it. It should also pass all keyword arguments (params) to the `update` method Additionally, all visual classes are expected to define a parameters dictionary.

The 'render' method get called with a single position argument, the current time for the frame. It, as the name implies, is used to render the scene for the visual display.

A minimum implementation of a `PlanarVisual` would look like this:
```python
from mappapp.core.visual import PanarVisual

class BlackAndWhiteGrating(PlanarVisual):

    def __init__(self, *args, **params):
        PlanarVisual.__init__(self, *args)

        self.update(**params)


    def render(self, frame_time):
        """This function is called at least once for every new rendered frame"""

```
The above implementation would, however, not display anything, because we didn't tell it what to do. 

In order to make a visual class display something when active, we need to define a **program**. MappApp uses the [VisPy](https://github.com/vispy/vispy) library for fast and easy 2d and 3d visualization. Generally, a program consists of a geometric model of something to be displayed (e.g. a 2d plane, cube, sphere, ...) and two so-called shader programs, a vertex and a fragment shader, which perform geometric transformations on model coordinates and determine fragment (pixel) colors based on those coordinates and additional global variables (uniforms). VisPy uses OpenGL to accomplish visualizations (for more in-depth information on how to program 2d and 3d visualizations, have a look at [this](https://learnopengl.com/Getting-started/OpenGL) great tutorial).

Visual maps, like `PlanarVisual` or `SphericalVisual`, take care of basic transformations. For most cases it suffices to use a standard vertex shader which calls the predefined GLSL function `mapped_position()`:
```glsl
// planar_grating.vert


```


```python
from vispy import gloo

from mappapp.core.visual import PanarVisual

class BlackAndWhiteGrating(PlanarVisual):

    vertex = """"""

    def __init__(self, *args, **params):
        PlanarVisual.__init__(self, *args)

        self.plane = plane.VerticalXYPlane()
        self.index_buffer = gloo.IndexBuffer(np.ascontiguousarray(self.plane.indices, dtype=np.uint32))
        self.position_buffer = gloo.VertexBuffer(np.ascontiguousarray(self.plane.a_position, dtype=np.float32))

        self.program = gloo.Program(

        self.update(**params)


    def render(self, frame_time):
        """This function is called at least once for every new rendered frame"""

```

### On a spherical surface (here using the 4-way projection optics)
