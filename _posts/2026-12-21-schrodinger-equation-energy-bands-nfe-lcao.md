---
layout: post
title: "The Schrödinger Equation and Energy Bands: The NFE and LCAO Models"
date: 2026-12-21
categories: [solid-state-physics]
tags: [Schrödinger Equation, Energy Bands, Nearly Free Electron Model, LCAO, Wave Packets, Effective Mass]
description: "How the overlap between electron wave functions in neighboring potential wells helps us picture the width and curvature of energy bands."
usemathjax: true
comments: true
---

In this post, let's see if we can understand energy bands by looking at them alongside the Schrödinger equation. I'm not following a textbook as I work through this, so I may have gotten some things wrong. Think of this as an intuitive picture to help you get a feel for what's going on.

[Vibration Modes](/vibration-modes/) → The interaction term between eigenmodes

## The NFE (Nearly Free Electron) and LCAO (Linear Combination of Atomic Orbitals) models

There are several ways to model electron wave functions in a crystal. Two of the best-known models are NFE and LCAO. What makes one a better choice than the other? It depends on how tightly the electrons are bound to the atoms.

When an electron is tightly bound ($V \gg E$), its wave function looks more like an atomic orbital than a free-electron wave. When it's weakly bound ($V \ll E$), on the other hand, it behaves much more like a free electron. For $V > E$, the LCAO model works well with atomic orbitals as its basis functions. For $V < E$, the NFE model works well with free-electron plane waves as its basis.

![A localized orbital in a row of potential wells](/assets/img/lcao-localized.gif)

*For $V > E$, the electron is tightly bound. Its wave function is confined to a well and localized, much like an atomic orbital. That's why LCAO is a good fit here.*

![A high-energy electron wave extending across multiple wells](/assets/img/nfe-delocalized.gif)

*For $V < E$, the weakly bound electron's wave function spreads out instead of staying in one well. It's delocalized and behaves much like a free-electron wave, so the NFE model is a good fit.*

What I'd like to do here is connect the energy bands to a plot of the potential.

## What energy bands mean in real space

Here's what a periodic potential looks like. To keep the math simple, let's assume we have a one-dimensional crystal.

![Periodic potential in a one-dimensional crystal](/assets/img/bands-nfe-lcao-7.png)

There's an atom at each lattice site, and the electron's wave function sits in this periodic potential.

Now let's look at this from the perspective of the Schrödinger equation, which describes how the wave function behaves.

$$
-\frac{\hbar ^2}{2m}\frac{d^2\psi (x)}{dx^2}+V(x)\psi (x)=E\psi (x)
$$

As I keep mentioning, this is the time-independent Schrödinger equation. It holds for an electron wave function in a stationary state, that is, an energy eigenstate.

Both the eigenmodes we saw in the earlier post on vibration modes and the Bloch functions of electrons are examples of eigenstates.

Plot the energies $E$ of these eigenstates as a function of $k$, and what you see is an energy band.

![Energy bands with periodic boundary conditions](/assets/img/bands-nfe-lcao-11.png)

*Energy bands with periodic boundary conditions.*

Each point on these bands, then, corresponds to an eigenstate we get by putting a periodic potential into the Schrödinger equation.

## Energy bands when $V \gg E$

Now let's tie these bands back to the Schrödinger equation. The model we'll use here is LCAO (Linear Combination of Atomic Orbitals), in which we take linear combinations of orbitals. If the potential has little effect on the electron, you can use the nearly free electron model. If it has a strong effect, use LCAO. We'll use LCAO in the region where $V \gg E$ and NFE at higher energies.

[Wave Functions in a Periodic Potential Using LCAO](/wave-function-in-periodic-potential/)

[Energy Band](/energy-band/) → How to derive the energy bands in the LCAO model

As I mentioned, the eigenstates we get when we put a periodic potential into the Schrödinger equation make up the energy bands. We can look at the potential and the bands on the same energy scale. Here's a sketch of a periodic potential alongside its corresponding energy bands.

![Periodic potential and its corresponding bands on a common energy scale](/assets/img/bands-nfe-lcao-17.png)

Only the vertical axes share a scale, since both represent energy. The horizontal axes are different: one is in real space ($x$), the other in $k$-space. On the left is the periodic potential $V(x)$, and on the right is the band structure for that same $V(x)$. Notice how the first band lies within the wells, while the second band sits above them.

Remember how we explained the width of an energy band in terms of the splitting of eigenvalues due to the interaction term $\lambda$? See the post below.

[Perturbation Theory and the Energy Band Gap in the Nearly Free Electron Model](/nearly-free-electron-perturbation-and-band-gap/)

What this means is that the more the wave functions overlap, the greater the energy splitting.

Let's compare how much the wave functions overlap as we change the shape of $V(x)$.

For wave functions with energies below the potential barriers, we can solve the Schrödinger equation and plot the probability density like this.

![Electron probability density in a periodic potential](/assets/img/bands-nfe-lcao-21.png)

See how the probability density is higher where the potential is lower? That's because we're less likely to find the electron where the potential is high and more likely to find it down in a well where the potential is low.

What happens if we make the wells deeper?

![Probability density concentrated in deeper potential wells](/assets/img/bands-nfe-lcao-23.png)

Now we're even more likely to find the electron in a well and less likely to find it anywhere else. This is what we mean by *localized*. Instead of spreading out, the wave function bunches up in one spot.

So the deeper the wells, the more localized the wave functions become, and the less each one overlaps with its neighbors on either side.

This overlap plays the same role as the interaction term we talked about when we looked at eigenmodes.

The larger the interaction term, the more the eigenvalues split. In other words, the graph of $E$ against $k$ bends more. Its curvature is greater.

Now we can see why different energy bands have different curvatures.

## Energy bands when $V \ll E$

Let's look at $V \ll E$ this time. Here we're better off using the NFE model, which starts with free electrons, rather than LCAO, which starts with bound electrons.

[The Nearly Free Electron Model and Energy Bands](/nearly-free-electron-model-energy-bands/) → How to derive the energy bands in the NFE model

In the NFE model, we use free-electron plane waves of the form $e^{ikx}$ as our basis functions. If we expand the potential $V(x)$ in a Fourier series and solve the following Schrödinger equation, we get what's called the central equation. We then diagonalize the resulting matrix to find the electron eigenstates.

$$
-\frac{\hbar ^2}{2m}\frac{d^2\psi (x)}{dx^2}+V(x)\psi (x)=E\psi (x)
$$

Since the potential $V(x)$ is much smaller than the electron's energy $E$ ($V \ll E$), the electron isn't confined to a well. Its wave function spreads throughout space. In other words, it's delocalized and behaves almost like a free electron. So the dispersion basically follows the free-electron parabola $E(k) = \hbar^2 k^2/(2m)$. Its curvature tends to be greater than that of a band of tightly bound electrons.

## Comparing the energy bands with the potential

![Lower and upper energy bands alongside the potential wells](/assets/img/bands-nfe-lcao-29.png)

Let's come back to this figure. The two bands here represent states bound within the potential wells and states above the wells. As we saw earlier, the wave functions inside the wells should be more localized than those above them, so they should overlap less.

![Individual wave functions and their superposition below the potential barriers](/assets/img/bands-nfe-lcao-31.png)

*I plotted the wave functions for energies below the barriers individually and then laid them on top of one another. There's barely any overlap.*

If there's no overlap at all, the wave function in each well forms an independent system, and nothing propagates. That's the case in the figure below. With no interaction between the wells, there's no sign of propagation. And since the overlap is zero, the energy band is completely flat, too.

![A wave packet with no hopping between wells](/assets/img/bands-nfe-lcao-33.gif)

*Zero wave-function overlap (hopping term $t = 0$).*

When the hopping term $t > 0$ but $V \gg E$, there is some overlap, but it's so small that the wave functions barely interact. When we diagonalize the Hamiltonian to find the eigenstates, the eigenvalues split only slightly.

This gives the wave packet a small group velocity.

![Slowly propagating wave packet in the lower band](/assets/img/bands-nfe-lcao-35.gif)

*Wave packet propagation for $t > 0$ and $V \gg E$.*

By contrast, wave functions with energies above the wells are spread out (delocalized), so they behave like free-electron waves.

This gives us an energy band with greater curvature, and we likewise measure a higher group velocity for the wave packet.

![Wave packet propagation above the potential wells](/assets/img/bands-nfe-lcao-37.gif)

*Wave packet propagation for $V \ll E$.*

So in the lower energy band, there's less energy splitting and the curvature is smaller. The upper energy band has greater curvature.

![Comparison of the curvatures of the two bands](/assets/img/bands-nfe-lcao-29.png)

*The band with smaller curvature (bottom) and the band with greater curvature (top).*

What does this mean for us? Well, I'm sure there are all sorts of implications I don't know about yet. One example is that this picture can help explain why holes in the valence band tend to have a larger effective mass than electrons in the conduction band. The idea here is that the valence band, being lower in energy than the conduction band, has less curvature.

Anyway, I think getting a feel for this can give you a lot of physical intuition.

This concludes the post. Thank you for taking the time to read it in full.

*This post reflects my own understanding and may contain errors. Questions are always welcome, so please feel free to ask.*
