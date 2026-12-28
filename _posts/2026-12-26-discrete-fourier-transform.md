---
layout: post
title: "The Discrete Fourier Transform (DFT)"
date: 2026-12-26 16:40:31 +0900
categories: [mathematics]
tags: [Fourier Transform, Discrete Fourier Transform, Fourier Series, Sampling, Inner Product]
description: How do we turn a Fourier integral into a sum a computer can evaluate? Let’s sample a function and see where the frequencies in its DFT come from.
usemathjax: true
comments: true
---

Today I’d like to look at the discrete Fourier transform (DFT). It’s what lets us take the Fourier transform we learned about in math and put it to work in engineering.

## The Fourier transform

I’ve written about the Fourier transform so often that if you’ve been following along, you’re probably pretty familiar with it by now. Let’s just go over the main idea before we move on.

A periodic function repeats the same shape at regular intervals. Whether it’s a sawtooth, a square wave, or some bumpy, uneven pattern, we can build up a surprisingly complicated shape by adding together simple waves like sines and cosines.

We can’t just pick any waves we like, though. Each one has to fit a whole number of cycles into one period of the original pattern. Say the pattern repeats every second, so $T=1$ second. We take waves with periods $T$, $T/2$, $T/3$, and so on, give each one the right weight, and add them up to recover the original shape.

![A black periodic waveform above its red, green, and blue components](/assets/img/dft-2.png)

*Add the second, third, and fourth graphs together and you get the first.*

It’s easier to see in the figure. The red, green, and blue waves have periods $T$, $T/2$, and $T/3$, respectively. In terms of frequency, that’s $f$, $2f$, and $3f$. Add just those three simple waves and you get the much more complicated black waveform at the top. Writing a periodic function as a sum of these basic waves gives us a **Fourier series**.

The same idea works if we replace time $t$ with position $x$. Suppose $f(x)$ repeats every distance $a$. The spatial counterpart of frequency is the wavenumber $k$, which tells us how rapidly the wave oscillates as we move through space. We write $k=2\pi/\lambda$, where $\lambda$ is the length of one wavelength.

Since a whole number of cycles has to fit into a distance $a$, the allowed wavenumbers are integer multiples of $2\pi/a$. In other words, $k_n=n(2\pi/a)$ for $n=0,\pm1,\pm2,\ldots$.

Using the complex exponential $e^{ikx}$, we can write the Fourier series as follows:

$$
f(x)=\sum _{n=-\infty }^{\infty }c_n\, e^{ik_nx},\qquad k_n=\frac{2\pi }{a}n
$$

Each coefficient $c_n$ tells us how much of the wave with wavenumber $k_n$ is present in the original function. Now let’s change our point of view. Instead of plotting $f(x)$ at each position $x$, we plot $c_n$ at each wavenumber $k_n$. We call this **reciprocal space**, or $k$-space. It gives us another way to describe the same periodic function.

![A periodic function and the discrete peaks of its spectrum](/assets/img/dft-6.png)

*The periodic function $f(x)$ on the left and its representation in $k$-space on the right.*

On the left, a fairly complicated shape repeats every distance $a$. On the right, the components of this particular function show up only at $k=0,\pm2\pi/a,\pm4\pi/a,\pm6\pi/a$.

But plenty of things in the real world don’t repeat. What do we do with a function that isn’t periodic?

Imagine stretching the period $a$ out to infinity. The pattern appears once, and we wait forever for the next copy. In effect, we have a nonperiodic function.

Now look at the spacing between points in $k$-space: $\Delta k=2\pi/a$. As $a$ grows, that spacing gets smaller and smaller. In the limit, the discrete spectrum gives way to a continuous curve. So even when a function has no period in $x$-space, we can represent it by integrating waves over a continuous range of wavenumbers. The process that takes us from $f(x)$ to this function $F(k)$ in $k$-space is the **Fourier transform**.

![A nonperiodic function above its continuous Fourier spectrum](/assets/img/dft-8.png)

*Top: the real-space function $f(x)$ as $a$ tends to infinity. Bottom: its Fourier transform $F(k)$ in $k$-space.*

Here’s the formula:

$$
F(k)=\frac{1}{\sqrt{2\pi }}\int _{-\infty }^{\infty }f(x)\, e^{-ikx}\, dx
$$

## The discrete Fourier transform

Let’s write that Fourier transform again. I’ll leave off the normalization factor out front for convenience.

$$
F(k)=\int _{-\infty }^{\infty }f(x)\, e^{-ikx}\, dx
$$

Here $x$ varies continuously, and the integral extends all the way from negative infinity to positive infinity. A computer can’t go through every point on a continuous curve, let alone do that over an infinite interval. We have to choose a finite interval and pick out individual points along the curve. This is where the DFT comes in.

Let’s take a stretch of the function of length $L$ and sample it at $N$ points.

![Continuous curve beside twenty samples of the same curve](/assets/img/dft-14.png)

*Left: the continuous function $f(x)$. Right: the same function sampled at 20 points.*

Here’s how we’ll space the samples:

- Length of the interval: $L$
- Distance between samples: $\Delta x=L/N$
- Position of each sample: $x_n=n\cdot\Delta x$, where $n=0,1,2,\ldots,N-1$

For the DFT, we treat this interval of length $L$ as one period. That gives us a discrete set of wavenumbers, just as it did for the Fourier series. Here are the spacing, the $m$th wavenumber, and the indices centered around zero for even $N$:

$$
\Delta k=\frac{2\pi }{L}=\frac{2\pi }{N\cdot \Delta x}
$$

$$
k_m=\frac{2m\pi }{L}=\frac{2m\pi }{N\cdot \Delta x}
$$

$$
m=-\frac{N}{2},\dots ,-1,0,1,\dots ,\frac{N}{2}-1
$$

Now we have everything we need.

## The inner product of functions

Let’s take another look at the Fourier transform:

$$
F(k)=\int _{-\infty }^{\infty }f(x)\, e^{-ikx}\, dx
$$

We can read this as an inner product. We’re comparing $f(x)$ with the wave $e^{ikx}$, whose complex conjugate $e^{-ikx}$ appears in the integral. And we can approximate an integral of a product with a Riemann sum:

$$
\int _a^bf(x)g(x)\, dx\approx \sum _{k=1}^Nf(x_k)g(x_k)\, \Delta x
$$

That’s the idea behind writing the inner product as a sum. If you’d like a closer look, I’ve linked my post on inner products at the end.

Applying the same idea to the Fourier transform gives us:

$$
F(k)=\int _{-\infty }^{\infty }f(x)\, e^{-ikx}\, dx\; \longrightarrow \; F(k_m)=\sum _{n=0}^{N-1}f(x_n)\, e^{-ik_mx_n}\, \Delta x
$$

Now multiply $k_m$ by $x_n$. Notice how the two factors of $\Delta x$ cancel:

$$
k_m=\frac{2m\pi }{N\cdot \Delta x}
$$

$$
x_n=n\cdot \Delta x
$$

$$
k_mx_n=\frac{2mn\pi }{N}
$$

That leaves us with a much simpler expression for the DFT:

$$
F(k_m)=\sum _{n=0}^{N-1}f(x_n)\, e^{-i\frac{2mn}{N}\pi }\cdot \Delta x
$$

Going the other way, we can recover the samples $f(x_n)$ with the **inverse discrete Fourier transform**. Here we label the same frequency bins from $0$ to $N-1$ instead of centering them around zero.

$$
f(x_n)=\frac{1}{L}\sum _{m=0}^{N-1}F(k_m)\, e^{i\frac{2mn}{N}\pi }
$$

![Samples of a function alongside their discrete Fourier spectrum](/assets/img/dft-28.png)

*Left: the samples of the original function $f(x)$. Right: their discrete Fourier transform.*

So the DFT isn’t a completely new idea. We take a finite set of samples from a continuous function and use inner products to pick out the individual components. The principle is the same as for the Fourier transform. We’ve just traded an integral ($\int$) for a sum ($\sum$) that a computer can evaluate.

## The drawback of computing the DFT directly

The DFT gives us a practical way to compute a Fourier transform. But there’s one big problem with evaluating the formula directly. It takes an awful lot of arithmetic!

$$
F(k_m)=\sum _{n=0}^{N-1}f(x_n)\, e^{-i\frac{2mn}{N}\pi }\cdot \Delta x
$$

Look at what it takes to find just one component $F(k_m)$. We have to multiply each of the $N$ samples, from $n=0$ through $N-1$, by the corresponding complex exponential and add up the results. And how many values of $k_m$ do we need? Another $N$.

That brings us to $N\times N$, so the work grows with the square of the number of samples. With 1,000 samples, that’s a million multiplications. With 100,000 samples, it’s ten billion.

The **fast Fourier transform (FFT)** cuts that number dramatically. In the [next post on the FFT](/fast-fourier-transform/), we’ll see how it does it.

This concludes the post. Thank you for taking the time to read it in full.

*This post reflects my own understanding and may contain errors. Questions are always welcome, so please feel free to ask.*

For more on inner products, see [The Inner Product and Orthogonality of Functions](/inner-product-and-orthogonality-of-functions/).

If you’d like a little more background on the Fourier transform, see [The 2D Fourier Transform](/2d-fourier-transform/).
