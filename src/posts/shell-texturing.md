---
title: What is Shell Texturing?
date: 2026-12-04
type: Blog
featured: true
order: 3
thumb: assets/shell-thumb.jpg
image: assets/shell-cover.jpg
titled: true
excerpt: How do video games render fur?.
---
Rendering hair is one of the most expensive and difficult effects in computer graphics. Even big Hollywood movies sometimes struggle with them, so how come games have been rendering hair for decades now? In this blog, we will be going over how games render fur with little computational power, using an algorithm known as **"shell texturing"**.

## Implementation

Let's start with rendering some grass. Consider we have a flat plane and it's the ground from where our grass will grow. For demonstration purposes, let's consider a green pixel to be grass and a black pixel to be the absence of grass. Since grass has no visual pattern to how it grows, we can simply use white noise to model it.

On the GPU, we don't have access to complex random generators which produce uniformly distributed numbers, but we can use hashing functions which do the same thing. We then create a seed by taking the UV coordinates of the plane and passing them to the hashing function, which gives a random number in the range of 0 - 1. If the value is greater than 0, we visualize it as green, and if it's less than or equal to 0, we visualize it as black.

$$
\begin{aligned} &\text{if (rng} > \text{0): } {\text{green}} \\ &\text{else: black} \end{aligned}
$$

But since we only have one ground plane, it will only give us one seed value. To generate more than one seed value, we multiply the UV coordinates by a density value (which can simply be the width and height of the plane).

$$
\text{seed} = \lfloor \text{uv} * \text{density} \rfloor
$$

If we have a density of 100, we would have 100 seed values. Now, if we were to visualize this, most of the values would be greater than 0, which would give us a plane that is mostly green. Now, we draw another square plane over our original plane, but this one would be a little bit above the ground. Since the new plane would have the same UV coordinates, this would give us the exact same seed values (same input == same output), but now rather than checking if the seed values are greater than 0, we check them against the new height of the plane.

$$
\begin{aligned} &\text{if (rng} > \text{h): } {\text{green}} \\ &\text{else: black} \end{aligned}
$$

This would result in more pixels being black, which means our grass was not tall enough to pass the check. Since most of the square would still be green, we do this same process of drawing planes over the previous planes and check their rng values against the previous plane's height value. We repeat this process until we have an arbitrary number of squares, like 16. This would result in our plane being mostly black, which means that most of our grass isn't freakishly tall, but this would mean we can't really see our grass. To combat this, we can simply tell the GPU to discard all the black pixels.

$$
\begin{aligned} &\text{if (rng} > \text{h): } {\text{green}} \\ &\text{else: discard} \end{aligned}
$$

This discards all the pixels we don't want, but now we would see that our plane is just a formless green blob.

![blocky-grass.png](/assets/shell/blocky-grass.png)

To get basic shading, we can multiply the grass's color with the height with an attenuation exponent (how black the black spots are), meaning grass that is closer to the ground would be shaded in a ton of black and the grass that is at a height would be shaded green.

$$
color \ast height^{attenuation}
$$

Resulting in some simple shading and a cohesive field of grass.

![grass-occlusion.png](/assets/shell/grass-occlusion.png)

The process of stacking shells on top of one another is known as "shell texturing" and has been used to simulate fields of grass or fur, but this looks very blocky; grass and fur in real life are strand-like.

To model any arbitrary surface, we can simply extrude the shell out from the normal of the base vertex. Essentially, for a sphere, we can simply draw more spheres on top of each other and extrude the shells out based on our desired distance in the vertex shader.

$$
\begin{gathered} \text{vertex.xyz} + = \vec{n} * \text{distance} * h \\ h = \text{normalized shell height} \end{gathered}
$$

This results in a green furry ball, which we can change to any color. The visual noise and the density of the "strands" give an illusion of complexity, while in reality it's just quads stacked on top of one another.

To get the hair to look more like hair in real life, we need longer grass, which we can simply do by increasing the distance between the shells, but this breaks the illusion of having actual grass, as we can see in-between the quads. To counter this, we can simply increase the shell count (a higher shell count will drop performance). To get something that is strand-like, we take the fractional part of our multiplied UV coordinates to operate in the local space.

$$
local space = frac(uv \ast density)
$$

The origin of the space is in the top left, so we can translate it to the center for easier handling.

$$
local space = frac(uv \ast density) \ast 2 - 1
$$

Now, we can identify how far the pixel is from its local center by calculating the magnitude of the translated local position. Now, we check if this distance is greater than our desired distance; if it is, discard the pixel.

$$
\begin{aligned} &\text{if (distance from center} > \text{thickness) } \\ &\text{discard} \end{aligned}
$$

Giving us cylindrical grass. Ideally, we want the thickness to taper off as the grass blade's height increases, so we can combine our discard checks into one by multiplying the thickness with the grass height minus the shell height.

$$
\text{if (distance from center} > \text{thickness} * (\text{rand} - h))
$$

Resulting in:

![grass-spiky.png](/assets/shell/grass-spiky.png)

If we now look at the sphere:

![furball-nophysics.png](/assets/shell/furball-nophysics.png)

It looks like a proper fur-ball. The lighting model I use is Valve's "Half Lambert".

$$
\vec{N} \cdot \vec{L} \ast 0.5 + 0.5
$$

The fur-ball looks a bit weird, as the strands are not falling down and reacting to the laws of gravity. To simulate that, we can just assign a basic direction vector when the ball is at rest. This default vector will point downwards. Now, we can simply add this direction vector to our vertex, multiplied by the displacement strength. We only want the displacement to affect the tips of the hair, which we can do by multiplying the vertex with the normalized height of the shell, with the curvature being an exponent (how much bend the strands should exhibit).

$$
\text{vertex} + = \vec{D} * \text{displacement strength} * \left( \frac{\text{shell index}}{\text{shell count}} \right)^{\text{curvature}}
$$

Our fur now droops down, which simulates a more realistic-looking ball of fur.

![fur-ball.png](/assets/shell/fur-ball.png)

To get the ball to move, we can simply pass the displacement vector to the GPU from the CPU.

This completes our shell texturing algorithm.

## Limitations

As shell texturing is just an illusion and not an actual hair simulation, there are a number of drawbacks to this algorithm. As there are no actual models of grass, viewing the fur at a grazing angle breaks the illusion, like with Sif in Dark Souls 1. We can either call it the style of our game, as Dark Souls does, or we can simply decrease the distance between the shells, but this would result in small grass, like in Genshin Impact.

![Sif-DS1.png](/assets/shell/Sif-DS1.png)

In truth, shell texturing is not used in modern gaming because developers have managed to find more sophisticated techniques for rendering hair, like in The Last of Us Part 1, but this doesn't mean that shell texturing has no value. Firstly, it is incredibly simple to implement. Secondly, it has immense value for learning and is a stepping stone to other, more complex algorithms for fur rendering.

## Conclusion

Shell texturing allows us to create an illusion of fur in video games without having to deal with all the problems that arise with complex hair rendering, like physics, lighting models, etc. Shell texturing has immense value for educational purposes and can be a great beginner project.

The code for this project is available on my GitHub.

Note: This blog was heavily inspired by Acerola's video on fur rendering, so make sure to drop by that video and show some love. His video is what made me confident in what I can implement, and I can't thank him enough for having such a great resource on YouTube.

## References

- [https://www.youtube.com/watch?v=9dr-tRQzij4&t=1176s](https://www.youtube.com/watch?v=9dr-tRQzij4&t=1176s)
- [https://hhoppe.com/fur.pdf](https://hhoppe.com/fur.pdf)
- [https://xbdev.net/misc_demos/demos/fur_course_notes/paper.pdf](https://xbdev.net/misc_demos/demos/fur_course_notes/paper.pdf)
