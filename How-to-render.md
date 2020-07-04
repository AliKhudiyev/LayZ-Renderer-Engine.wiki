# Renderers

There are two renderer types supported in the engine:
- 2D renderer
- 3D renderer

To get any type of renderer that you want to use to draw something on the screen there is a [pseudo-virtual static] function called **getRenderer** which gives the pointer to the demanded renderer.

```
auto renderer2D = Renderer2D::getRenderer();
auto renderer3D = Renderer3D::getRenderer();
```

All usable renderers are the children of an abstract renderer class which has generalized functions to ease developer's work. Not to mention, all renderers(except instance renderer) also use the batching technique to boost up the run-time performance. The list below shows some useful functions which are essential for rendering stuff:
- **store** function - used to store renderable objects or sprites in the "renderer memory" (actually in GPU VRAM).
- **draw** function - used to draw all the sprites [previously stored] in the "renderer memory".

```
renderer2D->store(renderable2D);
renderer2D()->draw();
```

## 2D Rendering
To render 2D objects there are two renderers available:
- **Renderer2D**
- **InstanceRenderer**
- **PixelRenderer**

### Renderer2D
This renderer is to render any type of 2D object on the screen. It is assumed that this renderer won't use depth or z-value for rendering, however, the depth of 2D objects can be modified as well in case they are to be rendered in 3D space.

### InstanceRenderer
**InstanceRenderer** is a child of *Renderer2D* and it renders objects one-by-one. That's to say there is one draw-call per object which becomes very inefficient to use when there are lots of objects to be rendered. The main purpose of this renderer is to see the compact of different rendering techniques.

### PixelRenderer
*PixelRenderer* is a child of *Renderer2D* and it is to simulate js-like rendering environment where a user can get pixel space and modify them as needed. Available functions are listed below:
- **setPixelAt** function - used to set a pixel color at a given pixel index or position defined in pixel space.
- **getPixelAt** function - used to sample a pixel at a given pixel index or position defined in pixel space.
- **updatePixels** or **draw** function - used to draw set pixels on the screen.

## 3D Rendering
To render 3D objects there is the renderer called **Renderer3D**.
