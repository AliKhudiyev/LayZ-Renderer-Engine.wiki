There are two renderer types supported in the engine:
- 2D renderer
- 3D renderer

All usable renderers are the children of an abstract renderer class which has generalized functions to ease developer's work. Not to mention, all renderers also use batching technique to boost up the run-time performance. The list below shows some useful functions which are essential for rendering stuff:
- **store** function - used to store renderable objects or sprites in the "renderer memory" (actually in GPU VRAM).
- **draw** function - used to draw all the sprites [previously stored] in the "renderer memory".

## 2D Rendering
To render 2D objects there are two renderers available:
- Renderer2D
- PixelRenderer

### Renderer2D
This renderer is to render any type of 2D object on the screen. It is assumed that this renderer won't use depth or z-value for rendering, however, the depth of 2D objects can be modified as well in case they are to be rendered in 3D space.

### PixelRenderer
*PixelRenderer* is a child of *Renderer2D* and it is to simulate js-like rendering environment where a user can get pixel space and modify them as needed.

## 3D Rendering
To render 3D objects there is the renderer called Renderer3D.
