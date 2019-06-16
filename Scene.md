# Scene
A `Scene` object represents a scene of content in manim. A scene contains [math objects](MObject) that are animated over continous time.

### Creating a Scene
In it's most basic form, a scene definition looks like this:

```python
class MyScene(Scene):
    def construct(self):
        pass # Scene definition.
```

### Adding objects to the scene
To add a [math object](MObject) to the scene, use the `add()` method.

```python
square = Square()
self.add(square)
```

### Playing animations
You can play an [`Animation`](Animation) through the `play()` method. Multiple animations can be running at once.
To wait until a (set) of animations have finished, use the `wait()` method. Execution will be paused until all currently running animations are finished.

```python
square = Square()
square.rotate(-3 * TAU / 8)
self.play(ShowCreation(square))
self.wait()
```

### Full example

```python
class SquareToCircle(Scene):
    def construct(self):
        # Prepare a pink circle.
        circle = Circle()
        circle.set_fill(PINK, opacity=0.5)
        # Prepare a rotated + flipped square.
        square = Square()
        square.flip(RIGHT)
        square.rotate(-3 * TAU / 8)
        # Pipeline the animation.
        self.play(ShowCreation(square))
        self.play(Transform(square, circle))
        self.play(FadeOut(square))
```
