# Animations
Animations are basically the *verbs* that do stuff to our MObjects, or *nouns*. Given the same Verb, most Nouns will do something approximating the same thing. Generally speaking, we can expect that they will do what they say on the tin. 

However, given the sheer number of possible combinations of *nouns* and *verbs*, it makes a lot more sense to demonstrate all of the different animations on one "Control" MObject, in this case the circle from Fig.1 of the [Getting Started](First-Animation) page

For now at least, the animations will be organized by File, and only include those with External Classes, or those that someone actually using the software would typically encounter, as opposed to something the Classes use Internally, or a Debugging/Dev tool.

***

## 0. - The Control
<details>
  <summary>Expand</summary><p>
  The Following Code will be used as a baseline for all the animations applicable to a 2D shape. It produces a 5s video of a static circle, featuring no animations or transitions. 

  The imports and comments have been omitted from our Control test, as there will be several examples. The control ends up looking like this:

  <p align="center"><img src="https://media.giphy.com/media/loYUoutccN14fXW7OV/giphy.gif" /></p>

  ```python
  class circleControl(Scene):
    def construct(self):
      circle = Circle()
      circle.set_fill(PINK, opacity=0.5)

      self.add(circle)
      self.wait(5)
  ```
  </p></details>
  
</p></details>

***

## 1. - Creation Animations
<details>
  <summary>Expand</summary><p>

  These Animations include the most basic methods of animating the creation and removal of *Nouns*

  <details>
  <summary>1.01 - ShowCreation/Uncreate</summary><p>
    One of the most basic animations you can make looks a lot like this. It is obviously   not *the* most basic, but it is pretty bare bones. This demonstrates most of the core concepts of manim, without getting too cluttered. Here is what it looks like: 

  <p align="center"><img src="https://media.giphy.com/media/THrzhW0Y0gN7iuYfBi/giphy.gif" /></p>


    ```python
    class squareShowUncreateA(Scene):
        def construct(self):
            square = Square()
            square.flip(RIGHT)
            square.rotate(-3 * TAU / 8)

            self.wait()
            self.play(ShowCreation(square))
            self.wait()
            self.play(Uncreate(square))
            self.wait()
    ```

    Lets break this down: 

      1. First we create an instance of `Square`,
      2. Then we flip the direction the square is facing, so it doesn't look weird
      3. We rotate the square onto one of its corners
      4. We tell our `Scene` instance to `wait(i=1)`, by default 1s, then we  draw the square with `ShowCreation`
      5. We wait again, then tell it to `Uncreate`, which is the reverse process
      6. Then we end it with wait to give the animation some padding

    This looks pretty smooth, and it is for the minimalist, wireframe shapes you throw at it. However, if you fill in some color in the square it looks a little... Off. See for yourself:

    <p align="center"><img src="https://media.giphy.com/media/JUAdxNnVsJ368NrrIr/giphy.gif" /></p>

    Its not necessarily bad, its just not what I expected, So keep that in mind.

  </p></details>

  <details>
  <summary>1.02 - DrawBorderThenFill</summary><p>

  This Animation draws the outline of the shape, and then fills in whatever color they may have as filling:

  <p align="center"><img src="https://media.giphy.com/media/f4OfUOLFw45WQDoXFR/giphy.gif" /></p>

  ```python
  class circleBorderFill(Scene):
    def construct(self):
        circle = Circle()
        circle.set_fill(PINK, opacity=0.5)

        self.play(DrawBorderThenFill(circle))
        self.wait(5)
  ```

  

  </p></details>
  
   <details>
  <summary>1.03 - Write</summary><p>

  Here we introduce the TextMobject, and both demonstrate Manim's ability to display text, in addition to its in-built Tex Functionality. 

  <p align="center"><img src="https://media.giphy.com/media/XFk2lN8fehnEUCRuDH/giphy.gif" /></p>

  ```python
  class textWrite(Scene):
    def construct(self):
        text = TextMobject("This is some \\LaTeX")

        self.play(Write(text))
        self.wait(2)
        self.play(Uncreate(text))
        self.wait(2)       
  ```

  </p></details>

  <details>
  <summary>1.04 - ShowIncreasingSubsets</summary><p>
    some text
      
  </p></details>

</p></details>

***

## X. - Template
<details>
  <summary>Expand</summary><p>

  Abstract

  <details>
  <summary>X.01 - Name1</summary><p>

  Some text

  ```python
  pass
  ```

  <p align="center"><img src="https://media.giphy.com/media/THrzhW0Y0gN7iuYfBi/giphy.gif" /></p>

  </p></details>

  <details>
  <summary>X.02 - Name2</summary><p>

  Some text

  ```python
  pass
  ```

  <p align="center"><img src="https://media.giphy.com/media/THrzhW0Y0gN7iuYfBi/giphy.gif" /></p>

  </p></details>

</p></details>

***

