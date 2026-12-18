---
title: How does Ghost of Tsushima render grass?
date: 2026-12-19
type: Blog
featured: true
order: 4
thumb: assets/got-thumb.jpg
image: assets/got-cover.jpg
titled: true
excerpt: The techniques behind GoT's grass.
---
Have you ever played a game and went "WOW! How did they do that?" That's exactly how I felt when I first played Ghost of Tsushima. Looking at those vast open fields and wondering, how is this playable? Luckily, the developers at Sucker Punch Studios were very open about how they implemented the grass in Ghost of Tsushima.

![Jin-Grass.png](/assets/got/Jin-Grass.png)

> **Note**: This is a rough implementation of the grass system employed by Sucker Punch Studios. The implementation of this grass would not be as optimized as Sucker Punch's productionized system implemented in Ghost of Tsushima. The implementation is done in Unity.

![scene3.png](/assets/got/scene3.png)

## Ground Plane

To get grass on the ground, we must have a ground plane where grass can grow.

![Plane.png](/assets/got/Plane.png)

Now that we have a plane, we have to divide it into chunks. Sucker Punch divides the world into multiple chunks and sub-chunks because they have a vast playable open world. The dividing of chunks into sub-chunks allows for better LOD culling and smooth rendering. I would be dividing my plane into only one level of chunk because I don't plan to have a massive open world.

![Chunks.png](/assets/got/Chunks.png)

## Grass blades

Sucker Punch (whom I would be calling SP from now on) mentioned that they procedurally generate the grass blades at runtime, meaning the grass is not actual geometry living on the CPU but actually living on the GPU. SP generate two blades of grass, one using 15 vertices for high LOD and one using 7 vertices for low LOD.

![LOD-Vertices.png](/assets/got/LOD-Vertices.png)

SP create the buffer for the positions on the CPU, which is then passed to the compute shader where the buffer is actually populated with position data. This method is called "indirect GPU instancing."

![Grass.png](/assets/got/Grass.png)

This gives us our grass. The grass is very uniform; all the blades of grass are facing in the same direction. SP mention they apply a small offset to the positions of the grass, which results in a reasonably uniform coverage of grass. We can also add some rotation to the grass blades, as all are facing in the same direction.

![RotatedGrass.png](/assets/got/RotatedGrass.png)

SP also mention they use Voronoi noise to form clumps of grass together. Alongside the Voronoi noise, SP use a Cubic-Bezier curve to model the bend of the grass.

![cubic-bezier.png](/assets/got/cubic-bezier.png)

Bezier curves are very useful. They have many useful properties: the vertex position of the grass blade is very easy to calculate, the derivatives are very easy to calculate (which are used to calculate the normals), and the control points enable a lot of control over the shape of the blade, which are useful for animations.

![Cubic.png](/assets/got/Cubic.png)

As we can see, the Voronoi noise gives us the clumping, while the Bezier curve introduces bend into the grass blades.

## Lighting and Normals

SP use artist-authored rounded normals, which give the grass blades a more rounded and natural look.

![sp-normals.png](/assets/got/sp-normals.png)

Since I am solo and don't have an artist, to simulate this effect, I use two rounded normals in the shader and blend between them. This gives a similar output.

![normals.png](/assets/got/normals.png)

SP then apply a view-space adjustment on the player's viewing angle, which makes the grass look lusher; they say that they shift the vertices slightly in the view space. There are no real implementation details. I just shift the vertices a bit in the view space before the transform is written out.

![LushGrass.png](/assets/got/LushGrass.png)

SP have some artist-authored textures for the grass where they control the gloss and color (diffuse). They enable specular and blend it with the surface normal to avoid aliasing. They also generate their own ambient occlusion. I have implemented kind of the same thing, where I have a simple gradient from the base to tip for colors and the ambient occlusion based on the density; sparsely populated areas will get less shading than densely populated areas.

![Lighting.png](/assets/got/Lighting.png)

I have increased the density a bit, and this is kind of looking something like grass right now, but it looks weird and not lush; it's clumping way too much because I was using the Voronoi noise to change the positions. I used the noise to influence only their height.

![fixedLighting-Voronoi.png](/assets/got/fixedLighting-Voronoi.png)

This results in a more evenly distributed field of grass, which allows for more uniformly distributed light and less dark areas. The above image on a 100x100 plane has about 6 million+ grass blades.

## LOD and Frustum culling

Now, let's talk about optimization. The grass is already looking decent, but it's useless if it does not perform well. SP knew that and implemented the chunking system from the start because they knew they wanted millions of blades of grass. As previously mentioned, SP had two variants of grass, 15 vertices and 7 vertices; the grass rendered close to the camera was 15 vertices and the grass further away from the camera was 7 vertices. This method of switching grass based on the distance is known as "LOD switching" or "level of detail switching."

![LODCulling.png](/assets/got/LODCulling.png)

The grass highlighted in green is high LOD, while the grass highlighted in orange is low LOD. This provides a general boost to the performance, as I recorded a 40% increase in my performance (from 38 FPS to about 53 FPS; the performance was tested on an AMD Vega 7 iGPU).
Rendering grass in half the resolution is all good and all, but how about not rendering the grass the camera can't see? This method is known as "Frustum culling". Simply speaking, we cull the grass the camera cannot see. The frustum is defined as the view pyramid emitting from the camera; anything in the pyramid is being rendered and the rest is being culled.

![culling.png](/assets/got/culling.png)

This provides a significant boost in performance, as in a single scene, only so much grass can be rendered. In my base scene, which had like 6 Million+ grass blades, over 3 Million+ grass blades are being culled. This represents a 55% reduction of grass being submitted to the GPU for being rendered.

## Wind and Miscellaneous

SP use a whole wind system to move the vertices, but since that is not the scope of this blog, I will simply be sampling a Perlin Noise to displace the Y axis of the grass blades. I can't post a video, so just imagine that the grass is being displaced by some wind, or you can view the GIF on my GitHub repository regarding this project.

![noise.png](/assets/got/noise.png)

This completes my implementation of the Ghost of Tsushima grass implementation. Here is a test scene for visualization.

![scene1.png](/assets/got/scene1.png)

On my Vega 7 iGPU, I was getting about 52 FPS on a 100x100 plane. This means that my implementation is relatively optimized. There is still room for more improvement, but since I am not productionizing the system and it is only for showcase, it works fine.
To make this scene more moody, we can add a post-processing fog effect.

![scene2.png](/assets/got/scene2.png)

This looks better, but the color of the grass is too bland. Let's change it so it resembles those lush green fields on the island of Tsushima.

![scene3.png](/assets/got/scene3.png)

## Conclusion

Ghost of Tsushima is one of the most beautiful games I have ever played, and all the credit goes to the excellent group of people at Sucker Punch, who managed to make a phenomenal game in all aspects. More credit is due, as they have multiple talks which are available on the GDC YouTube channel, which define many aspects of this game.

The code for this project is available on my GitHub.

## References

- https://www.youtube.com/watch?v=Ibe1JBF5i5Y&t=483s
- https://www.youtube.com/watch?v=bp7REZBV4P4
- https://www.youtube.com/watch?v=jw00MbIJcrk
- https://www.youtube.com/watch?v=PNvlqsXdQic
