---
layout: post
title: "The Uncertainty Principle"
date: 2026-12-26 00:18:06 +0900
categories: [quantum-mechanics]
tags: [Quantum Mechanics, Uncertainty Principle, Fourier Transform, Gaussian Distribution, Wave Packets]
description: Why does narrowing an electron’s wave packet broaden its momentum distribution? A look at Heisenberg’s uncertainty principle through standard deviations and Fourier transforms.
usemathjax: true
comments: true
---

Let’s start with a familiar inequality:

$$
\Delta x\Delta p\ge \frac{\hbar }{2}
$$

That’s the uncertainty principle. Werner Heisenberg first proposed it in 1927, and I don’t think it’s much of a stretch to say that it gets right to the heart of quantum mechanics.

Even if you haven’t studied science or engineering, you’ve probably heard some version of this explanation: “When we try to observe an electron, the very act of observing it changes its momentum. That’s why we can’t pin down both its position and its momentum.”

But where does the $\hbar/2$ in the equation come from? That story about disturbing the electron can’t tell us. More importantly, the inequality holds regardless of the instrument we use, even before we make a measurement.

So what does the uncertainty principle actually say? Let’s take a closer look.

## Standard deviation

$$
\Delta x\Delta p\ge \frac{\hbar }{2}
$$

Here, $\Delta x$ is the uncertainty in position and $\Delta p$ is the uncertainty in momentum. If you’re wondering what exactly that little $\Delta$ stands for, it’s the **standard deviation**.

The standard deviation measures how spread out the values are around their mean. We usually write it with the Greek letter $\sigma$:

$$
\ \ \sigma _x=\sqrt{\left\langle x^2\right\rangle -\left\langle x\right\rangle ^2}
$$

The angle brackets under the square root mean “take the average.” Here’s how we calculate the two averages:

$$
\left\langle x\right\rangle =\ \int _{-\infty }^{\infty }xP(x)\, dx
$$

$$
\left\langle x^2\right\rangle =\ \int _{-\infty }^{\infty }x^2P(x)\, dx
$$

Here, $P(x)$ is the probability density. In the graph below, the total area under the curve is 1. What fraction of that area lies in the narrow red strip? That’s the probability of finding the particle in that interval.

For an infinitesimal interval from $x$ to $x+dx$, the probability is $P(x)\,dx$. So if we weight each value of $f(x)$ by that probability and integrate $f(x)P(x)\,dx$ from $-\infty$ to $\infty$, we get the average, $\langle f(x)\rangle$.

![A red strip of width dx under the probability density curve, with the full area shaded blue](/assets/img/uncertainty-01.png)

Now take the average of the squares, $\langle x^2\rangle$, subtract the square of the average, $\langle x\rangle^2$, and take the square root. That gives us the standard deviation of the particle’s position. It’s easier to see what this tells us if we look at two graphs side by side.

![A narrow blue distribution and a wider red distribution, both centered at zero](/assets/img/uncertainty-02.png)

*Small standard deviation (left) and large standard deviation (right).*

The distribution on the left is narrow, and the one on the right is broad. Both are centered at $x=0$, so both have the same mean, $\langle x\rangle=0$. But what about $\langle x^2\rangle$?

Remember, we multiply each $x^2$ by the probability $P(x)\,dx$ of finding the particle between $x$ and $x+dx$. In the graph on the right, there’s a much better chance of finding the particle far from zero. And once we square $x$, values far to the left count just as much as values equally far to the right. So the broader distribution has a much larger $\langle x^2\rangle$ and, in turn, a larger standard deviation.

We can do exactly the same thing for momentum $p$:

$$
\sigma _p=\sqrt{\left\langle p^2\right\rangle -\left\langle p\right\rangle ^2}
$$

Again, we subtract the square of the mean momentum from the mean of $p^2$ and take the square root. This tells us how spread out the momentum values are around their mean.

Now, what does the spread in position have to do with the spread in momentum?

## The Fourier transform

Let’s think about the wave nature of a particle on a microscopic scale. In one dimension, a plane wave with wavenumber $k$ has momentum

$$
p=\hbar k
$$

This comes straight from de Broglie’s relation for matter waves:

$$
p=\frac{h}{\lambda }=\frac{h}{2\pi }\cdot \frac{2\pi }{\lambda }=\hbar k
$$

Since $\hbar$ is a constant, we can work with $k$ instead of $p$.

Now, $x$ and $k$ … Where have we seen those two together before? In the Fourier transform!

A Fourier transform takes a function of $x$ and gives us a function of $k$. So there’s a mathematical connection between the two. Let’s pick a wave function in $x$-space, transform it into $k$-space, and see for ourselves what happens to the standard deviations of the two probability distributions.

## The Gaussian distribution

First, we need a probability density for the particle’s position. Let’s use one of the most familiar examples, the Gaussian distribution:

$$
P(x)=\frac{1}{\sigma \sqrt{2\pi }}\exp \left(-\frac{(x-\mu )^2}{2\sigma ^2}\right)
$$

Here, $\mu$ is the mean and $\sigma$ is the standard deviation. The factor out front is the normalization constant. It makes the integral of $P(x)$ over all $x$ equal to 1.

![A Gaussian centered at μ with the region one standard deviation on either side shaded blue](/assets/img/uncertainty-03.png)

*The Gaussian probability density $P(x)$ in position space.*

In this example, the particle doesn’t have just one possible position. We’re most likely to find it near the center of the curve, but there’s a chance of finding it farther away, too.

What does this look like in $k$-space? Let’s set $\mu=0$ to keep the calculation simple. The **Born rule** tells us that the probability density is the squared magnitude of the wave function:

$$
P(x)=\left|\psi(x)\right|^2=\frac{1}{\sigma \sqrt{2\pi }}\exp \left(-\frac{x^2}{2\sigma ^2}\right)
$$

That gives us the magnitude of $\psi(x)$, but not its phase. For this example, let’s choose the phase to be zero everywhere. Then we can simply take the positive square root:

$$
\psi(x)=\left(\frac{1}{2\pi\sigma^2}\right)^{1/4}\exp\left(-\frac{x^2}{4\sigma^2}\right)
$$

Now we Fourier transform **the wave function**, not the probability density. I’ll write the wave function in $k$-space as $\psi(k)$, also denoted by $\phi(k)$:

$$
\psi(k)\equiv\phi(k)=\frac{1}{\sqrt{2\pi}}\int_{-\infty}^{\infty}\psi(x)e^{-ikx}\,dx
$$

$$
\psi(k)=\left(\frac{2\sigma^2}{\pi}\right)^{1/4}\exp\left(-\sigma^2 k^2\right)
$$

Finally, we apply the Born rule again, this time in $k$-space:

$$
P(k)=\left|\psi(k)\right|^2=\frac{2\sigma }{\sqrt{2\pi }}\exp \left(-2\sigma ^2k^2\right)
$$

![A Gaussian in k-space with the distance from the mean to one standard deviation marked as 1/(2σ)](/assets/img/uncertainty-04.png)

*The Gaussian probability density $P(k)$ in $k$-space.*

The variable has changed from $x$ to $k$, and the standard deviation has changed from $\sigma$ to $1/(2\sigma)$. What I find remarkable is that we get another Gaussian!

Multiply the two standard deviations together and we get

$$
\sigma _x\cdot \sigma _k=\frac{1}{2}
$$

So if we cut the width of this wave packet in half in position space, it gets twice as wide in $k$-space.

Could we do better by choosing a different shape? It turns out that this Gaussian wave packet gives us the smallest possible product of the two standard deviations. For any wave packet with finite standard deviations, the Fourier uncertainty inequality says

$$
\sigma _x\cdot \sigma _k\ge \frac{1}{2}
$$

All that’s left is to go back from wavenumber to momentum. Multiplying $k$ by $\hbar$ scales its standard deviation by the same factor, so we get

$$
p=\hbar k
$$

$$
\sigma _p=\hbar \sigma _k
$$

$$
\sigma _x\cdot \sigma _p\ge \frac{\hbar }{2}
$$

$$
\Delta x\Delta p\ge \frac{\hbar }{2}
$$

## What if the particle is localized at a single point?

Why did we give the particle a whole Gaussian distribution of possible positions in the first place? Couldn’t we just put it at one particular $x$?

We can describe that as an ideal limit. Imagine making the Gaussian narrower and narrower while keeping the area under it equal to 1. As $\sigma_x$ approaches zero, the probability density approaches a Dirac delta function:

$$
P\left(x\right)=\lim _{\sigma \to 0}^{ }\frac{1}{\sigma \sqrt{2\pi }}\exp \left(-\frac{(x-\mu )^2}{2\sigma ^2}\right)=\delta (x-\mu )
$$

![A single spike at the mean with unit area](/assets/img/uncertainty-05.png)

*The Dirac delta function in position space, the limit as $\sigma_x$ goes to zero.*

Meanwhile, $\sigma_k$ grows without bound. To see why, let’s look at the Fourier transform of the ideal position eigenstate $\delta(x-\mu)$. With the symmetric normalization convention, we get

$$
F\left(\delta (x-\mu )\, \right)=\frac{1}{\sqrt{2\pi }}\int _{-\infty }^{\infty }\delta (x-\mu )e^{-ikx}\, dx=\frac{1}{\sqrt{2\pi }}e^{-ik\mu }
$$

The phase depends on $k$, but the magnitude is constant. If we put the particle at the origin,

$$
\mu =0
$$

$$
\, F\left(\delta (x)\, \right)=\frac{1}{\sqrt{2\pi }}
$$

![A horizontal line extending across all wavenumbers at a height of 1/√(2π)](/assets/img/uncertainty-06.png)

*The Fourier amplitude is constant across all of $k$-space. The flat line represents an ideal limit, not a probability density we can normalize over the entire axis.*

## What the uncertainty principle means physically

An electron behaves like a wave. So how is it that we can detect one at a particular spot, just as we would a particle?

When we superpose waves with many different wavenumbers $k$, they can reinforce one another in a small region and largely cancel elsewhere. The result is a **wave packet**. The probability density is high in that small region, which is what we mean when we say the electron is localized.

![A localized wave packet beside three of its component waves with different wavenumbers](/assets/img/uncertainty-07.png)

*The wave packet (left) and some of the plane-wave eigenstates that go into it (right).*

But what if we squeeze the electron’s wave packet down toward a single point, like the Dirac delta function we just saw?

To represent that point mathematically, we’d have to superpose momentum eigenstates spanning the entire range of $k$. As we push the position uncertainty $\sigma_x$ toward zero, the momentum uncertainty $\sigma_p$ grows without bound. We can still measure momentum, but knowing the position more and more precisely leaves us less and less able to predict what momentum we’ll get.

There’s another consequence. For a free electron, the components of the packet have different energies, so their relative phases change with time. The narrow Gaussian packet we started with won’t stay narrow. The more tightly we squeeze it at first, the faster it spreads out.

![Animation of a sharply localized wave packet spreading over time](/assets/img/uncertainty-08.gif)

*A wave packet that starts out almost pointlike spreads rapidly as time passes.*

So the uncertainty principle isn’t a limit we’ll get around by building a better measuring instrument. The very waves we need to bring an electron’s position into sharper focus give it a broader range of possible momenta.

Somehow, while I was writing this, Christmas came and went. I hope you all had a lovely Christmas.

Wishing you a happy New Year in 2027, too!

This concludes the post. Thank you for taking the time to read it in full.

*This post reflects my own understanding and may contain errors. Questions are always welcome, so please feel free to ask.*
