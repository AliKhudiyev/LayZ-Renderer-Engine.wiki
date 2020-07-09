# Textures

The engine supports only 2D textures for now. To create a texture insert the texture path inside the constructor:

```
auto texture = new Texture("path/to/texture")
```

Maximum of 32 textures are supported per draw call. Supported image(texture) formats:
- PNG
- JPEG/JPG
- BMP

To add a texture to a sprite there is a function called **setTexture(const Texture* texture)**:

```
auto triangle = new Triangle(0.0, 0.0, 0.5, 1.0);
triangle->setTexture(texture);
```
If you want to unset the texture you can use **unsetTexture()**:

```
triangle->unsetTexture();
// or
triangle->setTexture(LYZ_NO_TEXTURE);
```

It has to be also mentioned that if there is an already set texture the sprite will be rendered with only that texture without its color and if no texture is applied then it will be rendered with its color.

*Note:* If no color is given to a sprite then by default it is going to be rendered black.

## Applying a texture
While applying a texture to a 2D sprite the process goes as follows:
1. Put the most left corner of the sprite in the left corner of the texture
2. Put the most right corner of the sprite in the right corner of the texture
3. Put the most top corner of the sprite in the top corner of the texture
4. Put the most bottom corner of the sprite in the bottom corner of the texture
5. Apply the intersecting sections of the texture to the sprite