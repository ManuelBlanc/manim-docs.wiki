# Animation

An object that is run by a [Scene](Scene) to change its structure or content. Animations are used to change a [MObject](MObject) in some way (like move its position over time).

In essence, it's a reusable logic block that describes a transition.

### `CONFIG` settings
+ `run_time` (default: `1.0`) How much does the animation run for?
+ `rate_func` (default: `smooth`) Interpolation function for the properties in the animation.
+ `name` (default: `None`) A name for the animation.
+ `remover` (default: `False`) Does the animation remove OR ADD a MObject from the screen? 
+ `lag_ratio` (default: `0`) A delay to introduce when applying this animation to subnodes in the MOBject graph.
              It's a ratio because it's a percentage of the total duration of the animation.
              Eg, when `1` it will apply the animation to each subnode in order.
+ `suspend_mobject_updating`(default: `True`) If true, calls to `self.mobject`'s internal updaters should do nothing.

### Manually animating properties
You can animate a property by calling the `play` method in the [`Scene`](Scene) with a bound method that changes a property.

```python
square = Square()
self.play(square.rotate, 1.5, run_time=2)
```

## Animation Catalog
Here are some commonly used animations defined in manim.

### `ShowCreation`

### `Uncreate`

### `DrawBorderThenFill`

### `Write`
Animate text been written letter-by-letter on the scene.

```python
greetings = TextMobject("Hello world!")
self.play(Write(greetings))
```

### `ShowIncreasingSubsets`

### `Transform`
Interpolate between two different [math objects](MObject). This object **modifies** its first argument.

```python
self.play(Transform(square, circle))
```

### `ReplacementTransform`
Like transform, but at the end of the animation it replaces the source object with the target.
This is a convenience class that has `"replace_mobject_with_target_in_scene": True`.

