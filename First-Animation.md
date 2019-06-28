# Preface - Authors Note: 
This page is *very* much still a WiP, and there are still several problems with it; Sections that are too long, or short, or vague, but the big thing I wanted to mention is that the Gifs in this page are playing at about half speed for some reason. I am not sure whats causing it, and they will either be fixed or replaced soon. 

Until I get around to that, or someone else does, keep that fact in mind. The problem is only effecting Gifs on my end. When compiling the Scene, and rendering it into an MP4 file, the videos play at the appropriate speed.

# This is a Scene

```python 
class MyScene(Scene):
    def construct(self):
        pass # Replace this with something interesting
```
More specifically, this is `MyScene` Our particular instance of the `Scene` Class

The `Scene` Class provides a framework to access all the necessary components of an animation. It is the Foundation of Manim, and all of our animations will contain some form of that basic structure.

That alone wont do much. In order to animate anything, we need to add something to the scene, which brings us to...

### MObjects

_MObjects_ - Math-Objects, pronounced "M\*Object", or "Mob\*jeks" if you are the kind of person who likes eating raw pasta, are all of the *nouns* associated with our animations. Shapes, Graphs, Numbers, Text, or anything else you might be animating, come in the form of Mobjects (Hereafter: Mobj's).

Pretty much everything goes in the `construct` method, so lets put something in there:


***
<p align="center"><b>BEHOLD!</b></p>
<p align="center"><img src="https://media.giphy.com/media/loYUoutccN14fXW7OV/giphy.gif" /></p>
<p align="center"><b>A CIRCLE</b></p>

***
What we just did was create `circle`, a local instance of `Circle`, a type of MObject. There are several config options you can manipulate, which we will get to later. For now we have simply created a circle object, then called the `add` method we are inheriting from the `Scene` class.

By default the circle outline is Red, and the center empty, but here we have decided to fill it in with something. Note that the outline is still Red. Here is the code so far:

```python
from manimlib.imports import *

class MyScene(Scene):
	def construct(self):
		circle = Circle() # Create an instance of the 'Circle' class
		circle.set_fill(PINK, opacity=0.5) # By default the circle is empty, and Red

		self.add(circle) # circle is not shown until it is created
		self.wait(5) # Tell the animation to wait 5 seconds
```


The image above is not actually a picture, by the way, its a gif, but we have not told the circle to do anything yet, we simply added it to the scene. Assuming that you have saved that code in a file named `testFile.py`, and you have properly installed manim you should now be able to compile it into a 5 second video of a circle doing nothing. *Amazing.* 

If you downloaded the github package, installed everything correctly, and put `testFile.py` in your manim directory, running 

`python -m manim testFile.py MyScene -pl`

will produce a 5 second long video, that will automatically play in your system's default mp4 player.

To break that down, we first tell python to treat manim like a script. Then, we tell manim that in the file `testFile.py` there is a scene named `MyScene`, that we would like to render that scene in low quality with the -l flag, and that we would like to play the video when its done rendering with the -p flag. More information on the [Launch Options](Launch-Options) Page.

But that video is not very interesting, so let's make our circle do something. In this case, we are going to put the Ancient Greeks to shame and Square a Circle.

***

### Animations
Animations are the *verb* to complement Mobj's. Most animations can be applied to most Mobj's with a reasonable chance that they do what you'd expect. The only things distinguishing most animations are which *verbs* are applied to what *nouns*

You can play an [`Animation`](Animation) through the `play()` method, and multiple animations can be running at the same time. In our case we want to turn our circle into a square. 

The thought process might go something like this: If you can create a circle by creating an instance of a `Circle` class, we can probably create a square the same way. You would be right about that, but as we know, just because you have created a square does not mean you have put it on screen. We could add it to the screen like our circle, but that doesn't really accomplish our goal. 

The *verb* we want here is `Transform`, and if we put all that together, we might end up at something like this:

```python
from manimlib.imports import *

class MyScene(Scene):
	def construct(self):
		circle = Circle()
		circle.set_fill(PINK, opacity=0.5)

		self.add(circle)
		self.wait()

		square = Square()
		self.play(Transform(circle, square))
		self.wait(2)
```
And it works! Here is what it looks like:


<p align="center"><img src="https://media.giphy.com/media/Z9z77sXDXh7FrG2ght/giphy.gif" /></p>

***

### Not bad, right?

Well, not bad for a first attempt anyway, but we won't be winning "Best Picture" with it. There are still several things we could tweak to make our animation smoother, and a little more lively, more interesting. We could:

+ More Shapes - Who doesn't like shapes?
+ Polish - Screen Transitions are what separate the wheat from the chaff
+ More Colors - You can never have too many colors. Fact.
+ Clean up your code - And maybe take a shower while you're at it

And if we did all of that, we might end up something like this this:

```python
from manimlib.imports import *

class MyScene(Scene):
	def construct(self):
		circle = Circle()
		circle.set_fill(PINK, opacity=0.5)

		square = Square()
		square.set_color(BLUE)
		square.set_fill("#19ffef", opacity=0.5)
		square.flip(RIGHT)
		square.rotate(-3 * TAU / 8)

		triangle = Triangle()
		triangle.scale(1.5)
		triangle.set_color(YELLOW)
		triangle.set_fill("#eaff0b", opacity=0.5)

		self.wait()
		self.play(FadeInFromDown(circle))
		self.wait()
		self.play(ReplacementTransform(circle, square))
		self.wait()
		self.play(ShrinkToCenter(square))
		self.play(SpinInFromNothing(triangle))
		self.wait()
		self.play(FadeOut(triangle))
		self.wait()
```
***

<p align="center"><img src="https://media.giphy.com/media/fqn3nhrOuLX2UKWMMc/giphy.gif" /></p>

***

### And that's it! 

You now have a functional animation, and the skills you need to start learning on your own! You'll be making garbage math memes in no time. Check the Other pages for a more in-depth look at individual topics.

***