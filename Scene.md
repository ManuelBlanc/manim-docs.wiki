A Scene is usually a piece of a longer animation that involves the same [math objects](MObject.md) and continuous time


```python
class MyCustomScene(Scene):
    def setup():
        # This is meant to be implement by any scenes which are comonly subclassed, and have some common setup involved before the construct method is called.
        pass

    def tear_down(self):
        pass

    def construct(self):
        pass  # Definition of the body of the animation
```