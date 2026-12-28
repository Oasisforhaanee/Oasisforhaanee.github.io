---
layout: post
title: "2D Fourier Transform"
date: 2026-12-23
categories: [mathematics]
tags: [Fourier Transform, Fourier Series, Reciprocal Lattice, Plane Waves]
description: Watch a surface take shape one plane wave at a time, then see how its discrete Fourier coefficients become a continuous spectrum in two dimensions.
usemathjax: true
comments: true
---

Last time, I wrote about the Fourier transform. This time, let’s see what it looks like in two dimensions.

## The 1D Fourier series

Before we get to the 2D Fourier transform, let’s go back to the Fourier series in one dimension.

The idea behind a Fourier series is that we can write a periodic function $f(x)$ as a sum of sines and cosines with particular periods.

Let me show you an example. The graph below shows how a signal changes with time. You can tell that it repeats at regular intervals, but it’s hard to tell much else just by looking at it, isn’t it?

![A repeating signal plotted against time](/assets/img/ft2d-01.png)

Now let’s put frequency $f$ on the horizontal axis instead of time $t$. The red graph below gives us a different way to look at the same signal. Read off the height of the red graph at $f$. That tells us how much of the wave at frequency $f$ to use. Do the same at $2f$ and $3f$, then add the three waves together. What do we get? The signal we started with.

The two graphs describe exactly the same physical state. It’s striking how different they look depending on which variable we choose. The Fourier transform is the tool that takes us from one description to the other, from time $t$ to frequency $f$.

![The same signal in time and its frequency spectrum in red](/assets/img/ft2d-02.png)

![The original signal and its three component waves](/assets/img/ft2d-03.png)

*Add the second, third, and fourth graphs together and you get the first one.*

## k-space

Just as we can go back and forth between time and frequency, we can use a Fourier transform to go between position $x$ and wavenumber $k$. In other words, we can take a function $V(x)$ and turn it into $V(k)$, with $k$ along the horizontal axis instead of $x$.

Let’s try this with a periodic function $V(x)$ in one dimension.

![A periodic potential and its spectrum at discrete wavenumbers](/assets/img/ft2d-04.png)

*The Fourier transform shows how we can write the periodic function above as a sum of waves with different wavenumbers.*

What this graph tells us is that we can build up $V(x)$ in the top panel by adding up waves of the form $e^{ikx}$ for the values of $k$ in the bottom panel, each with its own weight. Notice that $V(k)$ is nonzero only at certain multiples of a fundamental wavenumber: $G_1, 2G_1, 3G_1, \ldots$. This follows from the fact that the original function has period $a$.

Suppose, for example, that we have a function with period 4. If we want to write it as a sum of waves, can we include a sinusoid with period 3? No. Move over by 4 and that wave won’t be back in phase. For the sum to repeat, each surviving Fourier component has to complete a whole number of cycles in that distance. Periods of 1 and 2 both work, for instance.

So for a function with period $a$, the nonconstant harmonics have periods $a/n$, where $n$ is a positive integer.

The wavenumber $k$ tells us how much the phase changes per unit distance. Over one wavelength $\lambda$, the phase changes by $2\pi$, so $\lambda k=2\pi$. Since the wavelength is the spatial period of the wave, we get

$$
\frac{a}{n}k=2\pi
$$

$$
k=\frac{2n\pi }{a}
$$

So the only allowed values of $k$ are integer multiples of $2\pi/a$. This is the basic step in the reciprocal lattice. Including both directions and the constant term, the points in $k$-space lie at $k=(2\pi/a)n$, where $n$ is an integer.

![Equally spaced reciprocal lattice points separated by 2π/a](/assets/img/ft2d-05.png)

## The 1D Fourier transform

The Fourier series and the Fourier transform work on the same principle. The difference is that for the series we start with a finite period, whereas for the transform we let that period grow without bound.

With a Fourier series, a function of period $a$ gives us points spaced $2\pi/a$ apart in reciprocal space. As $a$ goes to infinity, $2\pi/a$ approaches zero. The separate points give way to a continuous spectrum.

![A real-space function and its continuous Fourier spectrum](/assets/img/ft2d-06.png)

*The real-space function $f(x)$ (top) and its Fourier transform $F(k)$ in reciprocal space (bottom).*

## The 2D Fourier series

Now let’s take this idea into two dimensions. We have an $x$-axis and a $y$-axis, and our basis functions are plane waves of the form $e^{i\mathbf{k}\cdot\mathbf{r}}$.

$$
\mathbf{k}=(k_x,k_y),\quad \mathbf{r}=(x,y)
$$

$$
e^{i\mathbf{k}\cdot \mathbf{r}}=e^{i(k_x,\ k_y)\cdot \left(x,\ y\right)}=e^{ik_xx}\cdot e^{ik_yy}
$$

This looks a lot like the $e^{ikx}$ we saw in the 1D Fourier series. Since $x$ and $y$ are independent coordinates, we can multiply the two factors together and still vary one without affecting the other.

What do these basis functions actually look like? Let’s take a look.

![Vertical bands of constant phase for k = (1, 0)](/assets/img/ft2d-07.png)

Here’s the plane wave $e^{i\mathbf{k}\cdot\mathbf{r}}$ for $\mathbf{k}=(1,0)$. Color represents phase. The wavefronts are perpendicular to the $x$-axis, and they look as though they’re traveling along it.

![Horizontal bands of constant phase for k = (0, 1)](/assets/img/ft2d-08.png)

This time $\mathbf{k}=(0,1)$. The wavefronts are perpendicular to the $y$-axis and appear to travel in the $y$-direction.

![Diagonal wavefronts for k = (1, 1)](/assets/img/ft2d-09.png)

Here $\mathbf{k}=(1,1)$. Since the wave vector points along $(1,1)$, the wavefronts are perpendicular to that diagonal and appear to move along it.

![Oblique wavefronts for k = (2, −1)](/assets/img/ft2d-10.png)

And here’s $\mathbf{k}=(2,-1)$. Again, the wavefronts are perpendicular to $(2,-1)$ and appear to travel in that direction.

Now let’s use these basis functions to represent a function in real space.

I’ve picked a two-dimensional function for this example. At each point $(x,y)$, I’ve plotted the value $f(x,y)=z$ as a height along the $z$-axis. The function repeats every 2 units in both the $x$- and $y$-directions.

![A surface repeating along both horizontal axes](/assets/img/ft2d-11.png)

*The pattern of $f(x,y)$ repeats indefinitely with period 2 in both directions.*

![One square cut from the repeating surface](/assets/img/ft2d-12.png)

*Here I’ve cut out just the part where $0\leq x,y<2$.*

Let’s see how the surface takes shape as we add more and more of the plane waves we just looked at.

### 1 basis function

![Reconstruction using the plane wave with the largest weight](/assets/img/ft2d-13.png)

I’ve started with just the plane wave that carries the most weight. The height along the $z$-axis is the real part of the plane wave.

### 2 basis functions

![The two strongest components and their sum](/assets/img/ft2d-14.png)

Here I’ve used the two basis functions with the largest weights. You can see each relative weight above its plot on the left. The bump is starting to look a little more like the one we want, but we’re still pretty far off.

### 4 basis functions

![The four strongest components and the resulting surface](/assets/img/ft2d-15.png)

Now we’re using the four basis functions with the largest weights. Can you see the shape we’re after starting to emerge?

### 9 basis functions

![Reconstruction from the nine strongest components](/assets/img/ft2d-16.png)

With the nine largest contributions, we’re already quite close to the original shape.

### 16 basis functions

![Reconstruction from the sixteen strongest components](/assets/img/ft2d-17.png)

Here’s what we get with the sixteen largest contributions.

Did you notice that the wave vectors in the labels only show integers? There’s a common factor of $2\pi/a$, which in this case is $2\pi/2=\pi$. Just as we saw with the reciprocal lattice in the 1D Fourier series, each component of the allowed wave vectors has to be an integer multiple of $2\pi/a$.

### 100 basis functions

![A 100-term reconstruction beside the original surface](/assets/img/ft2d-18.png)

On the left is the graph I got using the 100 basis functions with the largest weights. On the right is the original function. You can barely tell the two surfaces apart!

Here’s why that matters: we can build up a surface from plane waves in two dimensions just as we built up a signal from sinusoids in the 1D Fourier series.

## The same surface in k-space

Remember what the Fourier transform does? It takes a function in real space and expresses it in reciprocal space, or $k$-space.

In two dimensions, we can label each plane wave we used to build $f(x,y)$ by a point $(k_x,k_y)$. The value at that point tells us the weight of that plane wave, in other words, its Fourier coefficient.

Here’s what our function looks like in $k$-space.

![Discrete Fourier coefficients of the periodic surface in two dimensions](/assets/img/ft2d-19.png)

Since the function had period 2 in both directions, the spectrum is discrete. We only get contributions at points where $k_x$ and $k_y$ are integer multiples of $\pi$.

## The 2D Fourier transform

This time, instead of making the function repeat every 2 units, let’s put $f(x,y)$ on a plane that stretches out infinitely in every direction.

![A single nonperiodic surface on the plane](/assets/img/ft2d-20.png)

Now $f(x,y)$ sits on an infinite plane and doesn’t repeat.

If we want to think about this function in terms of a Fourier series, we can imagine letting its period grow to infinity. As $a$ goes to infinity, the reciprocal lattice spacing $2\pi/a$ goes to zero. So instead of adding up a discrete series, we have to integrate. That gives us the Fourier integral, which is what we use in the Fourier transform.

Applying this idea to our function, here’s what we get in $k$-space.

![The continuous two-dimensional spectrum of the nonperiodic function](/assets/img/ft2d-21.png)

![The real-space surface and its Fourier transform side by side](/assets/img/ft2d-22.png)

*The original function (left) and its Fourier transform (right). The forward transform takes us from left to right, and the inverse transform takes us back.*

The first equation below expresses $f(x,y)$ as a superposition of plane waves. The second tells us how to find the coefficient $c(\vec{k})$ for each one.

$$
f(x,y)=\frac{1}{2\pi }\int _{-\infty }^{\infty }\int _{-\infty }^{\infty }c(\vec{k})e^{i\vec{k}\cdot \vec{r}}\, dk_x\, dk_y
$$

$$
c(\vec{k})=\frac{1}{2\pi }\int _{-\infty }^{\infty }\int _{-\infty }^{\infty }f(x,y)e^{-i\vec{k}\cdot \vec{r}}\, dx\, dy
$$

The Fourier transform isn’t limited to one dimension. We can use it in two dimensions and even in three. I hope that watching the surface take shape in these pictures gives you a better feel for what the Fourier transform is really doing.

If you’d like to dig a little deeper into the idea and its applications, take a look at these two posts:

- [The Fourier Transform in Quantum Mechanics](/fourier-transform-in-qm/) — how the Fourier series leads to the Fourier transform and what that means for waves.
- [The Reciprocal Lattice](/reciprocal-lattice/) — how reciprocal space ($k$-space) relates to the Fourier transform.

This concludes the post. Thank you for taking the time to read it in full.

*This post reflects my own understanding and may contain errors. Questions are always welcome, so please feel free to ask.*
