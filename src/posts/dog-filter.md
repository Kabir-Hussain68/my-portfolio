---
title: Post-Processing : Difference of Gaussians
date: 2026-11-14
type: Blog
featured: true
order: 2
thumb: assets/dog-thumb.jpg
image: assets/dog-cover.jpg
titled: true
excerpt: Aesthetically pleasing edge lines by blurring twice.
---
Effective Edge detection has a never ending rabbit hole of research in computer graphics, there exists many different edge detection algorithms like, the industry standard Sobel Operator, Canny Edge detector, etc. All of these algorithms look distinctly different and have their own benefits and drawbacks. This effective edge detection can be achieved by blurring a image twice. This method is known as the **"difference of Gaussians"** or  **"DoG"** for short.

## Basic DOG

Let's take an image and apply a Gaussian blur with any standard deviation. The image is effectively blurred. Now we take the same image and blur it again, using a scalar on the standard deviation. This gives us two images, where one is more blurred than the other. Now we subtract the two images.

$$
D = G_\sigma - G_{k\sigma}
$$

Before showing the output, let's pass it through a threshold function, where anything greater than the threshold is white and anything below it is black. This threshold function further accentuates the edge lines.

$$
T_{\varepsilon}(u) = \begin{cases} 1 & : u \ge \varepsilon \\ 0 & : \text{otherwise} \end{cases}
$$

Now, time for the output.

![DOG-Basic-Comparison](/assets/dog/DOG-Basic-Comparison.png)

But how is it possible that the difference of two blurs results in effective edge detection?

## Why the DOG Gives Edge Lines

In signal processing, the Gaussian function is known as a "low-pass filter," which means that, given a signal, high frequencies are suppressed while low frequencies are often left unchanged. This suppression is determined by the standard deviation of the Gaussian function. Since we have two different Gaussian filters applied with differing standard deviations, the difference nets us a band-pass filter that only lets select frequencies through. Conveniently, these frequencies tend to be areas of high contrast, which usually correspond to edges.

![Gaussain-Difference](/assets/dog/Gaussain-Difference.png)

## Extended DOG

That was that until 2012, when Holger Winnemöller and his team sought to add more artistic control and to unlock the DOG's true potential. They started by adding a simple scalar to the second blur, which already allows for a wider range of outputs.

$$
D = G_\sigma - \tau \cdot G_{k\sigma}
$$

This change was accompanied by a change to the threshold function, where anything below the threshold is now run through a parameterized hyperbolic tangent function.

$$
T_{\varepsilon}(u) = \begin{cases} 1 & : u \ge \varepsilon \\ 1 + \tanh\big(\varphi \cdot (u - \varepsilon)\big) & : \text{otherwise} \end{cases}
$$

These changes already improved the output, but there was a problem: this version of the DOG is very finicky. When "tau" increases, the average brightness of the output decreases, but the only way to emphasize edge lines is to increase "tau," which requires us to compensate by changing the other parameters. Winnemöller, unhappy with these interwoven parameters, decided to rewrite the DOG function so that the smaller blur increases alongside the larger Gaussian.

$$
D = (1 + \tau) \cdot G_\sigma - \tau \cdot G_{k\sigma}
$$

This simple change allows us to sharpen the edge lines without any change to the brightness. Here was born the **"Extended difference of Gaussians"**.

Now, time for an example:

![Extended-DOG-Comparison](/assets/dog/Extended-DOG-Comparison.jpg)

To add color to the image, we can sample the original image and multiply it with the output of the DOG. We can then add a scalar to control how much color we want in the output. This gives us a very stylized image.

![DOG-Extended-Color](/assets/dog/DOG-Extended-Color.png)

The difference of Gaussian allows us to create very stylized image and give multiple looks. There is endless possibilities of images we can create with this but there remains a problem, certain images have alot of noise when the Extended DoG is applied.

## Flow DoG

On some images, increasing the sharpness makes it very clear just how much of the output is affected by noise, making it impossible in some scenarios to bring out the edges without increasing the noise. To fix this problem, we use the edge tangent flow of the image to calculate our Extended DoG. Now, to calculate the edge tangent flow, the original image is convolved with the Sobel operator, which is:

$$
G_x = \begin{bmatrix} 1 & 0 & -1 \\ 2 & 0 & -2 \\ 1 & 0 & -1 \end{bmatrix} \ast I,\; G_y = \begin{bmatrix} 1 & 2 & 1 \\ 0 & 0 & 0 \\ -1 & -2 & -1 \end{bmatrix} \ast I
$$

We convolve the image because it gives us the approximation of the partial derivatives of the image. Then we use the same partial derivatives to construct a structure tensor, which is:

$$
	S = \begin{bmatrix} G_x \ast G_x & G_x \ast G_y \\ G_x \ast G_y & G_y \ast G_y \end{bmatrix} = \begin{bmatrix} E & F \\ F & G \end{bmatrix}
$$

Now, we Gaussian blur the structure tensor, and depending on the blur, we can get different styles. The standard deviation of this blur will be configurable. After blurring the structure tensor, we calculate the eigenvector by using the formula:

$$
\hat{t} = \begin{pmatrix} \lambda_1 - E \\ -F \end{pmatrix}
$$

where,

$$
\lambda_1 = \frac{1}{2} \cdot \left( E + G + \sqrt{(E - G)^2 + 4F^2} \right)
$$

The eigenvector points in the direction of least change, and now we have the map of the **"edge tangent flow."** We can use this map when we calculate the Gaussian blur for the two images, but now, rather than blurring the entire image, we just do a 1D blur across the edges. The standard deviation of this blur will also be configurable. 

After calculating the Gaussian blur for the two images, we calculate the DoG using the same extended DoG formula. This also doesn't completely resolve the noise problem; to reduce the impact of the noise, we have to smooth the output by doing an **"edge-aligned blur."** To blur along the edges, we have to use the edge tangent flow, which is known as the **"vector flow field,"** where the vectors point in the direction of edge lines.

Currently, we have only used this map on a single-pixel basis, but we can travel along the edge lines if we desire. We start by sampling our center pixel along with its corresponding vector in the flow field, then we calculate the Gaussian for this image (as you guessed it, the standard deviation of this blur will be configurable as well), and then we shift our UV coordinates by the vector, repeating this until we exceed the kernel size for the blur. Then we do the same thing for the opposite direction. This process in image processing is known as **"line integral convolution"** and is used for visualizing flow fields.

After applying the edge-aligned blur, we get a much cleaner image compared to the extended DoG. The output render has a lot of aliasing issues; to fix that, we can just do another line integral convolution to smooth the jagged edges (and as is the tradition, the standard deviation of that blur will be configurable as well). 

![DoG-Flow.png](/assets/dog/DOG-Flow.png)

We can now get a render where we can sharpen edges more while having less impact from the noise. With so many parameters, the filter is very configurable. To introduce color into the image, we simply multiply the image with the original color, but to get a better, more painterly output, we make use of two-point linear interpolation, where we interpolate from black to the image color and from the image color to white. However, this looks unnatural. To make it look somewhat natural, we blend it onto a paper texture, giving us a more natural image (I am just very bad at art, so the output may not look great, but trust me, with proper parameters it would look natural). 

![girl-comparison.jpg](/assets/dog/girl-comparison.jpg)

Color blending unlocks more stylization options like watercolor. I will not implement that, but you are free to try—the world is your oyster.

## Conclusion

The Difference of Gaussians allows us to create very stylized images and give multiple looks. There are endless possibilities of images we can create with this. It's remarkable how the DoG is able to create such different combinations of images without any effect in combination with it. That's all from me for the DoG filter.

The code for this project is available on my GitHub. 

Note: This blog was heavily inspired by Acerola's video on the DoG operator, so make sure to drop by that video and show some love. His video is what made me confident in what I can implement, and I can't thank him enough for having such a great resource on YouTube.

## References

- <https://users.cs.northwestern.edu/~sco590/winnemoeller-cag2012.pdf>
- <https://www.youtube.com/watch?v=5EuYKEvugLU&t=6s>
