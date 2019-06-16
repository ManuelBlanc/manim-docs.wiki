# MObject

MObject is an object drawn on the screen. It provides base properties for its subclasses and it can be used as a container or layout tool for other nodes. For example, you might add a collection of nodes as children to an SKNode that all move together within the scene; because nodes inherit the properties of their 


### Properties

#### `points` (shape)
A N×3 `numpy.array` specifying the object's shape.

#### Style attributes
This include, but are not limited to:

```
color
stroke_width
fill_opacity
```

#### `submobjects` (children)
A list of `MObject` instances that are part of this object's node graph.


### Creating a TeX math object

```python
formula = TexMobject("\\frac{d}{dx}", "x^2", "=", "2x")
self.play(Write(formula[0:2]))
```

### Example

```python
circle = Circle(color=PINK, stroke_width=1)
```