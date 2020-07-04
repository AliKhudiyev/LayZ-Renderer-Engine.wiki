# Renderables

**Renderable** class is responsible for all renderable objects in the *LayZ* renderer engine. Any renderable is constructed from the given vertex positions.

```
auto renderable2D = new Renderable(coords2D);
auto renderable3D = new Renderable(coords3D);
```

The class provides some primitives listed below:
- **Line** renderable
- **Triangle** renderable
- **Rectangle** renderable
- **Circle** renderable

## Line
**Line** renderable is constructed by taking two vertex positions.

```
auto line = new Line(LYZ_COORD2(0.0, 0.0), LYZ_COORD2(1.0, 1.0));
```

## Triangle
**Triangle** renderable can be constructed in a couple of ways:
- By taking positions of three vertices
- By taking a line and a height(draw from the middle of the line perpendicularly)

## Rectangle
**Rectangle** renderable is constructed by taking a single vertex position, width, height and a corner type.

```
auto rectangle = new Rectangle(LYZ_COORD2(0.0, 0.0), 1.0, 1.0, RectCorn::UL);
// UL - Upper Left
// UR - Upper Right
// BL - Bottom Left
// BR - Bottom Right
```

## Circle
**Circle** renderable is constructed by taking a center position, radius and a level of smoothness.

```
auto circle = new Circle(LYZ_COORD2(0.0, 0.0), 1.0, 0.5);
// Smoothness level : 0.0 - 1.0
```