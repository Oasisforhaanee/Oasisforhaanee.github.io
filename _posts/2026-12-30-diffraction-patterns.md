---
layout: post
title: "Diffraction Patterns"
date: 2026-12-30 21:33:30 +0900
categories: [quantum-mechanics]
tags: [diffraction, interference, Fourier transform, double slit]
description: "How Huygens’ principle leads from the bright and dark fringes in Young’s double-slit experiment to the Fourier transform of an aperture."
usemathjax: true
comments: true
---

If you took physics in high school, you’ve probably heard of experiments with slits. Young’s double-slit experiment is so famous that even people who never studied science or engineering have probably heard of it. What makes these experiments work is diffraction.

In classical physics, we usually explain the results by comparing the distances light travels along different paths. There’s a lot more to that simple argument than meets the eye.

In this post, I’d like to explore what gives rise to a diffraction pattern.

## Young’s double-slit experiment

In the early 1800s, physicists were debating the nature of light. Was light a stream of particles, or was it a wave? Newton’s influence was so great that the particle theory he favored had considerably more support.

Then, in 1801, the British scientist Thomas Young presented an experiment that turned the tide. This was the double-slit experiment.

The setup is simple. Place a plate with two very narrow slits in front of a light source. Put a screen behind the plate and see how the intensity of the light varies across the screen.

![A light source facing two narrow slits and a screen](/assets/img/diffraction-01.png)

*The setup for the double-slit experiment.*

If light consisted of particles traveling in straight lines, wouldn’t the particles that passed through the two openings leave just two bright stripes on the screen, each the same shape as its slit?

![Two straight paths and two narrow intensity peaks](/assets/img/diffraction-02.png)

*In this particle picture, we’d expect to see two stripes resembling the slits.*

But that’s not what Young saw. Instead of two stripes, a whole series of alternating bright and dark bands appeared on the screen. This is an **interference pattern**.

![Alternating bright and dark fringes and the corresponding intensity profile](/assets/img/diffraction-03.png)

That result was the opposite of what the particle picture predicted. If we think of light as a wave, though, the explanation is straightforward. Waves spread out from the two slits and interfere with each other. Where they reinforce each other, we see a bright band. Where they cancel each other out, we see a dark one.

Thanks to this experiment, the wave theory of light was almost universally accepted until Einstein published his explanation of the photoelectric effect in 1905.

## Huygens’ principle

Why do we see that pattern of bright and dark bands? Before we analyze the double-slit experiment, let’s take a look at Huygens’ principle.

**Every point on an advancing wavefront acts as a source of new spherical waves that spread out in all directions.**

![Successive spherical wavelets spreading from points on a wavefront](/assets/img/diffraction-04.gif)

*As a spherical wave spreads out from a single source, points on the wavefront become sources in turn.*

In the simulation above, each of those points sends out another spherical wave. Repeat this process over and over, and you can see how the wave propagates.

## A classical look at the double-slit experiment

Now let’s use classical physics to analyze the experiment. According to Huygens’ principle, light spreads out in spherical waves after passing through the slits.

As the wave passes through the two narrow openings, each slit acts as a new source of spherical waves.

![Overlapping crests and troughs spreading from two slits](/assets/img/diffraction-05.gif)

*Each slit acts as a wave source.*

To trace the paths of the light that reaches a point $P$ on the screen, simply draw a line from each slit to $P$, as shown below.

![Two paths from the slits to the same point on the screen](/assets/img/diffraction-06.png)

*The paths the two waves take from the slits to $P$.*

Depending on where we choose $P$, the light from one slit may travel farther than the light from the other. We call the difference between those distances the **path difference**. Even if the waves leave the slits in phase, they can arrive at $P$ out of phase.

What does that mean for the brightness at $P$? The relative phase of the two waves changes as we move along the screen. When we add the two waves, the intensity is proportional to the squared magnitude of the resulting field, $\lvert E\rvert^2$. That’s what gives rise to the diffraction pattern.

![Two waves and their sum at three points on the screen](/assets/img/diffraction-09.gif)

*The relative phase varies across the screen. Where the waves add up to a large amplitude, $\lvert E\rvert^2$ is large and the screen is bright. Where the amplitude is small, the screen is dark.*

## Fraunhofer approximation

Now that we’ve seen why the fringes appear, let’s work out the path difference.

Suppose the distance $L$ from the slits to the screen is much greater than the separation $d$ between the slits, so $L \gg d$. In this far-field picture, we use the **Fraunhofer approximation**. We can treat the two rays that leave the slits and arrive at the same point on the screen as nearly parallel.

![Parallel rays with the extra distance marked in red](/assets/img/diffraction-07.png)

*In the Fraunhofer approximation, the path difference for the two rays reaching $P$ is $d\sin\theta$.*

Why is the path difference just the length of the red segment? Once we treat the rays as parallel, they travel equal distances along the two blue segments. All that’s left is the extra distance in red.

From the angle $\theta$ in the diagram and the slit separation $d$, we can write the length of that segment as $d\sin\theta$.

Each point on the screen corresponds to a particular angle $\theta$. At the very center, $\theta = 0$. Move up from the center and $\theta$ increases. Move down and it decreases.

![The angle changes as the observation point moves up and down the screen](/assets/img/diffraction-08.gif)

*Each position on the screen has its own value of $\theta$.*

So the path difference $d\sin\theta$ varies from point to point. That difference in distance translates into a difference in phase between the two waves:

- When the phase difference is $2n\pi$, where $n$ is an integer, the waves interfere constructively and the intensity reaches a maximum.
- When the phase difference is $(2n+1)\pi$, the waves interfere destructively and the intensity reaches a minimum.
- At phases in between, the waves neither reinforce nor cancel each other completely, so the intensity falls somewhere between the two extremes.

![Three pairs of waves and their sums at different points on the screen](/assets/img/diffraction-09.gif)

*Blue shows the wave from the upper slit and green the wave from the lower slit. From top to bottom, the phase differences are $\pi$, $0$, and $2\pi/3$.*

Now let’s see how we can extend this argument to diffraction patterns in general.

## Diffraction patterns

So far, we’ve used Huygens’ principle to treat each slit as a point source of spherical waves. Now imagine removing the plate altogether.

With the double slit, we only had to keep track of the phases of two waves. To find the intensity at $P$ now, we have to add the contributions from every point in the plane where the plate used to be, taking each wave’s phase into account.

![Paths from an unobstructed plane to P, with the extra distance marked in red](/assets/img/diffraction-plane.png)

*The field at $P$ is the superposition of all the waves that reach it from the plane.*

Let’s set $x=0$ at the center of the plane. Compare the paths from $x$ and from the origin to $P$. The red segment in the diagram shows the path difference:

$$\text{Path difference: }\Delta l=x\sin \theta$$

How do we turn that distance into a phase difference? The wavenumber $k$ tells us how much the phase changes per unit distance, so we multiply the path difference by $k$:

$$\text{Phase difference: }\Delta \phi =kx\sin \theta$$

We use the same angle $\theta$ for each $x$ because we’re working in the far-field approximation, where we assumed $L \gg d$.

Now let’s add the waves. We can represent their relative phases by terms of the form $e^{i\Delta\phi}$. As we divide the plane into finer and finer intervals, the sum becomes an integral. If every point emits a spherical wave, we can write the resulting field $E(\theta)$ at $P$ as follows, leaving out the common amplitude for simplicity.

![Geometry of the phase contributions from a continuous plane of sources](/assets/img/diffraction-11.png)

*Superposition at $P$ when every position $x$ emits a spherical wave.*

$$E(\theta )\propto \int _{-\infty }^{\infty }e^{-ikx\sin \theta }\, dx$$

Does that integral look familiar? It’s the Fourier transform!

$$F(k)=\int _{-\infty }^{\infty }f(x)\, e^{-ikx}\, dx$$

That’s the standard Fourier transform with the normalization factor omitted. In our expression for $E(\theta)$, we have $f(x)=1$, and $k\sin\theta$ takes the place of the frequency variable $k$. In other words, integrating $1\cdot e^{-i(k\sin\theta)x}$ gives us the Fourier transform of the constant function $f(x)=1$ evaluated at that frequency.

Here’s the result.

![A single spike in the forward direction and zero elsewhere](/assets/img/diffraction-12.png)

$E(\theta)$ is zero everywhere except at $\theta=0$. Why? Even if we look just slightly off axis, the path difference $x\sin\theta$ varies with $x$. When we add the waves from the entire plane, they cancel out. At $\theta=0$, every path difference is zero, so all the waves arrive in phase and interfere constructively.

This result comes from applying the Fraunhofer approximation to an infinite plane wave with no plate in its way.

What happens if we put the double slit back in?

Take a look at the simulation below. On the left, the yellow dots in the two slits are the sources in Huygens’ principle. Each one sends out a spherical wave.

Watch what happens each time a wave reaches $P$. The animation on the left pauses briefly, and a new arrow appears on the complex plane on the right. Each arrow represents the phase factor $e^{i\phi}$ of one wave, where $\phi$ is its phase at $P$. As we add the arrows tip to tail, the red arrow shows their sum. Its final length gives us the amplitude at $P$, and the square of that length tells us how bright the pattern is there.

![Spherical waves reach P one by one as their phase arrows add up on the complex plane](/assets/img/diffraction-double-slit-phasors.gif)

*Spherical waves spreading from the two slits according to Huygens’ principle.*

Let’s write this out mathematically.

Now spherical waves originate only at the positions $x$ where the plate has openings. To describe this mathematically, let’s introduce a function $C(x)$ that equals 1 wherever there’s an opening and 0 wherever the plate blocks the light.

![Two rectangular openings in the double-slit aperture function](/assets/img/diffraction-13.png)

*$C(x)$ equals 1 only at the openings.*

Multiply the integrand by $C(x)$, and all the contributions from the blocked regions automatically drop out. Only the spherical waves from the two slits remain. That gives us the field $E(\theta)$ for the double slit:

$$E(\theta )\propto \int _{-\infty }^{\infty }C\left(x\right)e^{-ikx\sin \theta }\, dx$$

![Only waves from the two openings contribute to the field at P](/assets/img/diffraction-two-openings.png)

Once again, the integral is a Fourier transform, this time of $C(x)$. That means we can predict the diffraction pattern just from the shape of the openings.

First, take the Fourier transform of $C(x)$ to get the combined amplitude $E(\theta)$. Then square its magnitude to get the intensity on the screen: $I(\theta)\propto\lvert E(\theta)\rvert^2$.

![The two rectangular slits and the oscillating amplitude of their Fourier transform](/assets/img/diffraction-amplitude.png)

*Left: the aperture function $C(x)$. Right: its Fourier transform, $E(\theta)$.*

![Double-slit interference peaks under a broad diffraction envelope](/assets/img/diffraction-14.png)

*The graph of $\lvert E(\theta)\rvert^2$ has the same shape as the double-slit intensity profile we saw earlier.*

![Bright red double-slit fringes fading on either side of the center](/assets/img/diffraction-double-photo.png)

*An actual double-slit diffraction pattern (Pusan National University).*

Notice how the bright and dark bands in the photograph match the peaks and minima in the intensity graph.

So whatever shape the slit takes, if we know its aperture function $C(x)$, we can predict its diffraction pattern.

Below is the prediction we get by taking the Fourier transform for a single slit. Compare it with the actual single-slit diffraction pattern. They look almost identical.

![A rectangular single slit and its diffraction profile with a broad central peak](/assets/img/diffraction-15.png)

*Top: the single-slit aperture function $C(x)$. Bottom: the diffraction pattern obtained from its Fourier transform.*

![Simulated single-slit intensity as a function of angle](/assets/img/diffraction-16.png)

*A detailed simulation of single-slit diffraction (Northwestern University).*

![A bright central band with fainter bands on either side](/assets/img/diffraction-single-photo.png)

*An actual single-slit diffraction pattern (Samsung Display Newsroom).*

In this post, we used Huygens’ principle to derive the connection between diffraction patterns and reciprocal space ($k$-space). Both X-ray diffraction (XRD) and the diffraction patterns we see in transmission electron microscopy (TEM) follow from this same principle. That’s why I’d call this one of the most important ideas we’ve covered so far in our discussion of Fourier transforms.

If I get the chance, I’d like to connect what we’ve learned here with the uncertainty principle and look at the double-slit experiment from the perspective of quantum mechanics.

That's all for this post. Thanks for reading.

*This post reflects my own understanding, so there may be errors. Questions are always welcome, so feel free to ask.*

## Image credits

- Double-slit diffraction photograph: Pusan National University, General Physics Laboratory, [“Single Slit and Double Slit Diffraction”](https://gplab.pusan.ac.kr/gplab/44357/subview.do).
- Single-slit diffraction simulation: Northwestern University, Department of Physics and Astronomy, The Virtual Physics Laboratory, “N-Slit Diffraction.”
- Single-slit diffraction photograph: [Samsung Display Newsroom](https://news.samsungdisplay.com/17968).
