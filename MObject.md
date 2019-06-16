# MObject

MObject is an object drawn on the screen. It provides base properties for its subclasses and it can be used as a container or layout tool for other nodes. For example, you might add a collection of nodes as children to an SKNode that all move together within the scene; because nodes inherit the properties of their 

### Attributes
#### `points` (shape)
A N×3 `numpy.array` specifying the object's shape. This is how all math objects are internally represented.

#### Style attributes
This include, but are not limited to:

```
color
stroke_width
fill_opacity
```

#### `submobjects` (children)
A list of `MObject` instances that are part of this object's node graph.


### Creating math objects
#### `TextObject`
A plain text object.

**Arguments**
+ `text` A string label.


#### `TexMobject`
A math object containing mathmode LaTeX.

**Arguments**
+ `*chunk` One or more chunks of LaTeX.

```python
formula = TexMobject("\\frac{d}{dx}", "x^2", "=", "2x")
self.play(Write(formula[0:2]))
```

#### `Rectangle`
An axis-aligned rectangle.

**Arguments**
+ `height` (default: `2.0`)
+ `width` (default: `4.0`)


#### `Square`
A square is a rectangle with equal side length.

**Arguments**
+ `side_length` (default: `2.0`) Side length.


#### `Arc`
An arc of a circle

**Arguments**
+ `start_angle` (default: 0) The angle (in radians) at which the arc starts. **TODO** How do angles work?
+ `angle` (default: `TAU / 4`) The arclength in radians.

#### `Circle`
A circle is an arc with an `angle` of 2π.


#### Line
A line segment joining the start and end points.

**Arguments**
+ `start` (default: `LEFT`)
+ `end` (default: `RIGHT`)


#### `Arrow`
An arrow is a line with a tip at the `end`. Receives the same arguments.


### Modifying the object's shape

#### `MObject.scale`
Scales the object by a specified factor.

**Arguments**
+ `scale_factor` Factor to scale by.
+ `about_edge` (default: `None`) Edge indicating which side of the object to scale about.
+ `about_point` (default: object center) Point from which to do the scaling.


#### `MObject.shift`
Receives a list of vectors. Translates the object by the total sum.

**Arguments**
+ `*vectors` One or more vectors to translate by.


#### `MObject.rotate`
Rotate an object.


#### `MObject.rotate_about_origin`
Convenience function to rotate an object about its coordinate origin.

**Arguments**
+ `angle`
+ `axis` (default: `OUT`)
+ `axes` (default: `[]`)


#### `MObject.flip`
Reflect the object through an axis.

**Arguments**
+ `axis` (default: `UP`) Axis through which to flip the object.


#### `MObject.fade`
Fade out an object.

**Arguments**
+ `darkness` (default: `0.5`)
+ `family` (default: `True`)

### Modifying the object's look

#### `MObject.set_color`
Change the object's color.

**Arguments**
+ `color` (default: `YELLOW_C`)
+ `family` (default: True`)
