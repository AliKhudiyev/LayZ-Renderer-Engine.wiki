# Renderables

**Renderable** class is responsible for all renderable objects in the *LayZ* renderer engine. Any renderable is constructed from the given vertex positions. The vertex positions have to follow each other in consecutive order.

```
vector<coord2_t> coords2D {
   LYZ_COORD2(0.0, 0.0),
   LYZ_COORD2(1.0, 1.0),
   LYZ_COORD2(1.0, 0.0)
};
vector<coord3_t> coords3D {
   LYZ_COORD2(0.0, 0.0, 0.0),
   LYZ_COORD2(1.0, 1.0, 0.0),
   LYZ_COORD2(1.0, 0.0, 0.0)
};

auto renderable2D = new Renderable(coords2D);
auto renderable3D = new Renderable(coords3D);
```

The class provides some primitives listed below:
- **Point** renderable
- **Line** renderable
- **Triangle** renderable
- **Rectangle** renderable
- **Circle** renderable

## **Point**
**Point** renderable is constructed by taking a position and size. A point is a square, however, in the case of drawing a circular point it can be set either in the constructor or with the help of a function called *makeCircular(bool)*.

```
auto point1 = Point(0.0, 0.0, 1.0);
auto point2 = Point(0.0, 0.0, 1.0, LYZ_POINT_CIRCULAR);

auto point3 = Point(0.0, 0.0, 1.0, LYZ_POINT_CIRCULAR);
point3->makeCircular(false);
```

## Line
**Line** renderable is constructed by taking two vertex positions and an optional thickness. The thickness can also be set with the help of a function called *setThickness(float)*.

```
auto line1 = new Line(0.0, 0.0, 1.0, 1.0);        // thickness is set to 1.0 by default
auto line2 = new Line(0.0, 0.0, 1.0, 1.0, 2.0);   

auto line3 = new Line(0.0, 0.0, 1.0, 1.0, 2.0);
line3->setThickness(0.5);
```

## Triangle
**Triangle** renderable can be constructed in several ways:
- By taking positions of three vertices
- By taking a center point and a base length and a side length (isosceles triangle)
- By taking a center point and a length (equilateral triangle)

```
auto triangle1 = new Triangle(-0.5, 0.0, 0.0, 0.5, 0.5, 0.0);  
auto triangle2 = new Triangle(0.0, 0.0, 0.5, 1.0);             // isosceles
auto triangle3 = new Triangle(0.0, 0.0, 1.0);                  // equilateral
```

## Rectangle
**Rectangle** renderable can be constructed in several ways:
- By taking 4 vertex positions
- By taking a single vertex position, width and height.

```
auto rectangle1 = new Rectangle(-0.5, -0.5, -0.5, 0.5, 0.5, 0.5, 0.5, -0.5);
auto rectangle2 = new Rectangle(0.0, 0.0, 1.0, 1.0);
/* 
* The position given to the Rectangle is the upper left corner of a constructed rectangle
* when the coordinate system is defined as follows:
* 1. The bottom of the screen is -1 and the top side is 1 on OY axis
* 2. The left of the screen is -1 and the right side is 1 on OX axis
*
* So, when the OY axis is reverted upside-down it is going to be the bottom left corner of the rectangle!
*/
```

## Circle
**Circle** renderable is constructed by taking a center position, radius and a level of smoothness(optional, by default it is set to 0.5). The level of smoothness can also be set with the help of a function called *setSmoothness(float)*.

```
auto circle1 = new Circle(0.0, 0.0, 1.0);
// Smoothness level is adjusted automatically.

auto circle2 = new Circle(0.0, 0.0, 1.0);
circle2->setSmoothness(0.25);   // Smoothness level : 0.0 - 1.0

// or you can use setNVertices() function
circle2->setNVertices(30);
```

Actually by using _Circle_ class any "_n_-tagon" can be rendered. For this purpose, it is recommended to use the function called **setNVertices(unsigned nvertices)**:

```
auto octagon = new Circle(0.0, 0.0, 1.0);
octagon->setNVertices(6);   // since octagon has 6 vertices
```

## Renderable attributes
There are several attributes that can be set for any renderable. They are listed below:

- coordinate(s)
- color
- texture
- depth or z-value
- color (un)filling

The functions to set these attributes are listed below:

- **setCoordAt(unsigned index, const coord_t& coord) / setCoords(const vector<coord_t>& coords)**
- **setColor(const color_t& color)**
- **setTexture(const Texture\* texture) / unsetTexture()**
- **setDepth(float depth)**
- **noFill(bool fill = false)**