# Camera

Cameras are an important part of rendering stuff on the screen and thus the engine tries to keep it simple to work with them. There are two cameras available:
- **Orthographic Camera**
- **Perspective Camera**

## Orthographic Camera
An orthographic camera is mainly used in the 2D rendering process since it is not capable of rendering the depth in a scene. To create an orthographic camera there is a static function of the base *Camera* called **getOrthographicCamera(...)**:

```
auto orthograpicCamera = Camera::getOrthographicCamera(...);
```

### What can you do with an orthographic camera?
???

## Perspective Camera
A perspective camera is mainly used in the 3D rendering process. The main reason is that it is capable of rendering the depth in a scene and therefore, it gives a more realistic perspective or view to the 3D objects and the environment itself. To create a perspective camera there is a static function of the base *Camera* called **getPerspectiveCamera(...)**:

```
auto perspectiveCamera = Camera::getPerspectiveCamera(...);
```

### What can you do with a perspective camera?
???