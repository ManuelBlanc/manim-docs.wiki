# Preface - Author's Note
The Gifs in this page are playing at about half speed for some reason. I am not sure whats causing it, and they will either be fixed or replaced soon. 

Until I get around to that, or someone else does, keep that fact in mind. The problem is only effecting Gifs on my end. When compiling the Scene, and rendering it into an MP4 file, the videos play at the appropriate speed.

# Animations
Animations are basically the *verbs* that do stuff to our MObjects, or *nouns*. Given the same Verb, most Nouns will do something approximating the same thing. Generally speaking, we can expect that they will do what they say on the tin. 

However, given the shear number of possible combinations of *nouns* and *verbs*, it makes a lot more sense to demonstrate all of the different animations on one "Control" MObject, in this case the circle from Fig.1 of the [Getting Started](First-Animation) page

For now at least, the animations will be organized by File, and only include those with External Classes, or those that someone actually using the software would typically encounter, as opposed to something the Classes use Internally, or a Debugging/Dev tool.

***

## 0. - The Control
The Following Code will be used as a baseline for all the animations applicable to a 2D shape. It produces a 5s video of a static circle, featuring no animations or transitions:

```python
class ControlCircle(Scene):
	def construct(self):
		circle = Circle()
		circle.set_fill(PINK, opacity=0.5)

		self.add(circle)
		self.wait(5)
```
The imports and comments have been omitted from our Control test, as there will be several examples. The control ends up looking like this:

<p align="center"><img src="https://media.giphy.com/media/loYUoutccN14fXW7OV/giphy.gif" /></p>

***

## 1. - Creation Animations

### 1.1

### 1.2

### 1.3

### 1.4

### 1.5

### 1.6

***

## 2. - Fading Animations

***

## 3. - Growing Animations

***

## 4. - Indication Animations

***

## 5. - Movement Animations

***

## 6. - Rotation Animations

***

## 7. - Transformation Animations

***
