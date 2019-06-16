# Scene
A `Scene` object represents a scene of content in manim. A scene contains [math objects](MObject) that are animated over continous time.

### Creating a Scene
In it's most basic form, a scene definition looks like this:

```python
class MyScene(Scene):
    def construct(self):
        pass # Scene definition.
```

Here's a more elaborate example:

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
