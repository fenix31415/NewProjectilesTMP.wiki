Some of the features work with _shapes_. This is a **set of points** placed in space. The points are located **relative** to the starting point and the direction of the figure.\
At the moment, the following features works with figures:
* [MultiCast](MultiCast): placing new projectiles at points on the figure.
* [Followers](Followers): following projectiles to points on the figure.

## Figure

This is an object with the following fields.

* `shape`: a **method** of [placing](Position-Pattern#figure-shape) points in the figure.
* `count`: **number of points** in the figure (default: 1).
* `size`: some figures have a custom size.
* `planeRotate`: an angle to **rotate** a figure (default: 0). It rotates relative to its direction.

### Figure Shape

The points can be located in the following patterns.

* `Single` (default): all points are in the **center** of the figure.
* `Line`: the points are on a straight **line**.
* `Circle`: the points are arranged in a **ring**.
* `HalfCircle`: the points are arranged in a **semiring**.
* `FillSquare`: the points are located in a **square**.
* `FillCircle`: the points are arranged in a **circle**.
* `Sphere`: the points are located on the **sphere**.
