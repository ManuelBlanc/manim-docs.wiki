# Animations
Animations are basically the *verbs* that do stuff to our MObjects, or *nouns*. Given the same Verb, most Nouns will do something approximating the same thing. Generally speaking, we can expect that they will do what they say on the tin. 

However, given the shear number of possible combinations of *nouns* and *verbs*, it makes a lot more sense to demonstrate all of the different animations on one "Control" MObject, in this case the circle from Fig.1 of the [Getting Started](First-Animation) page

For now at least, the animations will be organized by File, and only include those with External Classes, or those that someone actually using the software would typically encounter, as opposed to something the Classes use Internally, or a Debugging/Dev tool.

***

# The Concept

Something something, naming convention in camelCase for organization purposes

***

## 0. - The Control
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




***

## 1. - Creation Animations

### 1.01 - Show Creation

I am not going to use the control here, because this is literally the first thing people see when they look at Manim, and most people understand whats going on here.

It looks like this:

<p align="center"><img src="https://media.giphy.com/media/iJi0sJTxRy6pzLQm0v/giphy.gif" /></p>

```python
class SquareToCircle(Scene):
    def construct(self):
        circle = Circle()
        square = Square()
        square.flip(RIGHT)
        square.rotate(-3 * TAU / 8)
        circle.set_fill(PINK, opacity=0.5)

        self.play(ShowCreation(square))
        self.play(Transform(square, circle))
        self.play(FadeOut(square))
```

### 1.02 - 

### 1.03 - 

### 1.04 - 

### 1.05 - 

***

## 2. - Fading Animations

### 2.01 - 

### 2.02 - 

### 2.03 - 

### 2.04 - 

### 2.05 - 

### 2.06 - 

### 2.07 - 

### 2.08 - 

### 2.09 - 

### 2.10 - 

### 2.11 - 

***

## 3. - Growing Animations

### 3.01 - 

### 3.02 - 

### 3.03 - 

### 3.04 - 

### 3.05 - 

***

## 4. - Indication Animations

### 4.01 - 

### 4.02 - 

### 4.03 - 

### 4.04 - 

### 4.05 - 

### 4.06 - 

### 4.07 - 

### 4.08 - 

### 4.09 - 

### 4.10 - 

### 4.11 - 

### 4.12 - 

### 4.13 - 

### 4.14 - 


***

## 5. - Movement Animations

### 5.01 - 

### 5.02 - 

### 5.03 - 

### 5.04 - 

### 5.05 - 

***

## 6. - Rotation Animations

### 6.01 - 

### 6.02 - 

***

## 7. - Transformation Animations

### 7.01 - 

### 7.02 - 

### 7.03 - 

### 7.04 - 

### 7.05 - 

### 7.06 - 

### 7.07 - 

### 7.08 - 

### 7.09 - 

### 7.10 - 

### 7.11 - 

### 7.12 - 

### 7.13 -   

### 7.14 - 

### 7.15 - 

### 7.16 - 

### 7.17 - 

***

# Conclusion
I think we can all agree that we all learned a very valuable lesson today, about, uhh.. Friendship!... or something...