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

Before we analyze the double-slit experiment, let’s take a look at Huygens’ principle.

**Every point on an advancing wavefront acts as a source of new spherical waves that spread out in all directions.**

![Successive spherical wavelets spreading from points on a wavefront](/assets/img/diffraction-04.gif)

*As a spherical wave spreads out from a single source, points on the wavefront become sources in turn.*

In the simulation above, each of those points sends out another spherical wave. Repeat this process over and over, and you can see how the wave propagates.

## A classical look at the double-slit experiment

Now let’s use classical physics to analyze the experiment. According to Huygens’ principle, light spreads out in spherical waves after passing through the slits.

![Overlapping crests and troughs spreading from two slits](/assets/img/diffraction-05.gif)

*Each slit acts as a wave source.*

To trace the paths of the light that reaches a point $P$ on the screen, simply draw a line from each slit to $P$, as shown below.

![Two paths from the slits to the same point on the screen](/assets/img/diffraction-06.png)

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

Ultimately, the fringes appear because the two waves arrive at different points on the screen with different relative phases. It’s the wave nature of light that makes this possible.

Now let’s see how we can extend this argument to diffraction patterns in general.

## Diffraction patterns

So far, we’ve applied Huygens’ principle to two slits, treating each as a point source of spherical waves. What if we apply it to **every point across the opening** instead?

To find the intensity at $P$, we have to add up all the waves that reach it, taking their phases into account. As we saw earlier, the position of $P$ corresponds to an angle $\theta$, so we can write the resulting complex field at $P$ as $E(\theta)$.

![Rays from points across the aperture converging at P](/assets/img/diffraction-10.png)

*The field at $P$ is the superposition of the contributions from all points in the opening, each with its own phase.*

Let’s put the center of the slit at $x=0$. Compare the light that leaves a point a distance $x$ from the center with the light that leaves the center itself. When the two waves reach $P$, we can express both the path difference and the phase difference in terms of $x\sin\theta$. We use the same angle $\theta$ for both paths because we assumed $L \gg d$.

$$\text{Path difference: }\Delta l=x\sin \theta$$

$$\text{Phase difference: }\Delta \phi =kx\sin \theta$$

We can account for the relative phases by adding terms of the form $e^{i\Delta\phi}$. For a continuous distribution of sources, the sum becomes an integral. Suppose a spherical wave originates at every point in the slit plane. We can then write $E(\theta)$ at $P$ as follows.

![Geometry of the phase contributions from a continuous plane of sources](/assets/img/diffraction-11.png)

*Superposition at $P$ when every position $x$ emits a spherical wave.*

$$E(\theta )\propto \int _{-\infty }^{\infty }e^{-ikx\sin \theta }\, dx$$

Does that integral look familiar? It’s the Fourier transform!

$$F(k)=\int _{-\infty }^{\infty }f(x)\, e^{-ikx}\, dx$$

In our expression for $E(\theta)$, we have $f(x)=1$, and $k\sin\theta$ takes the place of the frequency variable $k$. In other words, integrating $1\cdot e^{-i(k\sin\theta)x}$ is exactly the same as taking the Fourier transform of the constant function $f(x)=1$ and evaluating it at that frequency.

Why did we use $f(x)=1$? We assumed that every point emits a spherical wave. In other words, there’s no plate blocking any of the light. The entire plane is open.

Here’s the result of the Fourier transform.

![A single spike in the forward direction and zero elsewhere](/assets/img/diffraction-12.png)

$E(\theta)$ is zero everywhere except at $\theta=0$. With nothing in its way, an incoming plane wave simply continues straight ahead as a plane wave. Look even slightly away from that direction, at any nonzero $\theta$, and all the contributions cancel out. No light reaches you there.

What happens if we put the double slit back in?

Now spherical waves originate only at the positions $x$ where the plate has openings. To describe this mathematically, let’s introduce a function $C(x)$ that equals 1 wherever there’s an opening and 0 wherever the plate blocks the light.

Multiply the integrand by $C(x)$, and all the contributions from the blocked regions automatically drop out. Only the spherical waves from the two slits remain. That gives us the field $E(\theta)$ for the double slit:

$$E(\theta )\propto \int _{-\infty }^{\infty }C\left(x\right)e^{-ikx\sin \theta }\, dx$$

![Two rectangular openings in the double-slit aperture function](/assets/img/diffraction-13.png)

*$C(x)$ equals 1 only at the openings.*

Once again, the integral is a Fourier transform, this time of $C(x)$. If we take the Fourier transform of $C(x)$ and square its magnitude to get the light intensity, here’s what we get.

![Double-slit interference peaks under a broad diffraction envelope](/assets/img/diffraction-14.png)

*Intensity calculated from the Fourier transform of $C(x)$.*

It’s the same intensity graph we saw earlier for the double slit!

Here’s what that means: **the far-field diffraction pattern is the squared magnitude of the Fourier transform of the function that describes the shape of the opening.**

So whatever shape the slit takes, if we know its aperture function $C(x)$, we can predict its diffraction pattern.

Below is the prediction we get by taking the Fourier transform for a single slit. Compare it with the actual single-slit diffraction pattern. They look almost identical.

![A rectangular single slit and its diffraction profile with a broad central peak](/assets/img/diffraction-15.png)

*Top: the single-slit aperture function $C(x)$. Bottom: the diffraction pattern obtained from its Fourier transform.*

![Simulated single-slit intensity as a function of angle](/assets/img/diffraction-16.png)

*A detailed simulation of single-slit diffraction (Northwestern University).*

![Photograph of a bright central red band and weaker bands on either side](/assets/img/diffraction-17.jpg)

*An actual single-slit diffraction pattern (Pusan National University).*

In this post, we used Huygens’ principle to derive the connection between diffraction patterns and reciprocal space ($k$-space). Both X-ray diffraction (XRD) and the diffraction patterns we see in transmission electron microscopy (TEM) follow from this same principle. That’s why I’d call this one of the most important ideas we’ve covered so far in our discussion of Fourier transforms.

In the next post, I’ll connect what we’ve learned here with the uncertainty principle and look at the double-slit experiment from the perspective of quantum mechanics.

This concludes the post. Thank you for taking the time to read it in full.

*This post reflects my own understanding and may contain errors. Questions are always welcome, so please feel free to ask.*

## Image credits

- Single-slit diffraction simulation: Northwestern University, Department of Physics and Astronomy, The Virtual Physics Laboratory, “N-Slit Diffraction.”
- Single-slit diffraction photograph: Pusan National University, General Physics Laboratory, [“Single Slit and Double Slit Diffraction”](https://gplab.pusan.ac.kr/gplab/44357/subview.do).
