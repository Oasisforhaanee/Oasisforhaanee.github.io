---
layout: post
title: "Nearly-Free-Electron Model and Energy Bands"
date: 2026-12-18
categories: [solid-state-physics]
tags: [Nearly Free Electron Model, Energy Bands, Bloch States, Scattering, Band Gap]
description: "From free-electron plane waves to the central equation, Bloch states, and the physical origin of a band gap in a weak periodic potential."
usemathjax: true
comments: true
---

Hello! In this post, let's explore the nearly-free-electron (NFE) model, one of the models used to describe electron wavefunctions and energy bands in crystals. Looking back at my earlier posts, I noticed several places where I had mixed this model with another approach, the linear combination of atomic orbitals (LCAO) model. I am writing this post to clarify the concepts and make the distinction more concrete.

Let's get started.

## Free-electron wavefunctions in one dimension

An electron in a region with no potential, $V(x)=0$, is called a **free electron**. We can obtain its eigenfunctions from the time-independent Schrödinger equation. Since $V(x)=0$, the potential term disappears:

$$
-\frac{\hbar ^2}{2m}\frac{d^2\psi (x)}{dx^2}=E\psi (x)
$$

Solving this equation shows that the free-electron eigenstates—the basis wavefunctions—have the following plane-wave form:

$$
\psi _k(x)=e^{ikx}
$$

Substituting this back into the Schrödinger equation gives the energy eigenvalue of each state:

$$
E(k)=\frac{\hbar ^2k^2}{2m}
$$

The resulting $E$–$k$ dispersion relation looks like this:

![Free electron dispersion](/assets/img/nfe-free-electron-dispersion.png)

## Reduced-zone scheme

In a crystal with atoms spaced a distance $a$ apart, the wavevectors $k$ and $k+2\pi/a$ have the same phase relation between lattice sites. Using this periodicity, we can shift the wavevectors by reciprocal-lattice vectors and represent all of them within the interval from $-\pi/a$ to $\pi/a$. This interval is the **first Brillouin zone**, or **1st BZ**.

![Reduced zone scheme](/assets/img/nfe-reduced-zone-scheme.png)

What we have obtained are eigenstates. A general wavefunction can be written as a superposition of these states:

$$
\psi (x)=\sum _{\ k}^{\ }c_ke^{ikx}
$$

## Wavefunctions in a periodic potential

Now let's consider a periodic potential.

For a free electron, the eigenstates were plane waves $e^{ikx}$. A general wavefunction can be expanded in this basis:

$$
\psi (x)=\sum _k^{\ }c_ke^{ikx}\quad (\text{for all }k)
$$

For a crystal with lattice spacing $a$, the potential $V(x)$ is a function with period $a$. Such a function can be expressed as a sum of components with periods $a$, $a/2$, $a/3$, and so on. This is the idea behind a Fourier series, which lets us write:

$$
V(x)=\sum _{n=-\infty }^{\infty }V_ne^{i\frac{2\pi n}{a}x}
$$

$$
G_n=\frac{2\pi n}{a}
$$

$$
V(x)=\sum _{n=-\infty }^{\infty }V_ne^{iG_nx}
$$

Here, $G_n$ is a reciprocal-lattice vector, and $V_n$ is the coefficient of the periodic component $e^{iG_nx}$ in $V(x)$. The constant term $V_0$ will be taken as zero in this example.

Let's substitute these expressions into the time-independent Schrödinger equation:

$$
-\frac{\hbar ^2}{2m}\frac{\partial ^2\psi }{\partial x^2}+V(x)\psi (x)=E\psi (x)
$$

$$
\frac{\hbar ^2}{2m}\sum _k^{\ }c_kk^2e^{ikx}+\sum _{n=-\infty }^{\infty }\sum _k^{\ }V_nc_ke^{i(G_n+k)x}=E\sum _k^{\ }c_ke^{ikx}
$$

Even though this expression looks complicated, it is still a superposition of basis wavefunctions. It comes from the expansion we introduced earlier,

$$
\psi (x)=\sum _k^{\ }c_ke^{ikx}\quad (\text{for all }k)
$$

with the potential term included in the Schrödinger equation.

We now want to extract only the component proportional to $e^{ik'x}$, with wavevector $k'$. To do this, multiply the entire equation by $e^{-ik'x}$:

$$
\frac{\hbar ^2}{2m}\sum _k^{\ }c_kk^2e^{i(k-k')x}+\sum _{n=-\infty }^{\infty }\sum _k^{\ }V_nc_ke^{i(G_n+k-k')x}=E\sum _k^{\ }c_ke^{i(k-k')x}
$$

Then integrate over space. This is the same procedure used to obtain a Fourier-series coefficient. The result is:

$$
\frac{\hbar ^2k'^2}{2m}c_{k'}+\sum _{n=-\infty }^{\infty }V_nc_{k'-G_n}=Ec_{k'}
$$

This equation tells us how the coefficient of the $e^{ik'x}$ component is determined. In the Schrödinger equation, the potential term multiplies $V(x)$ by $\psi(x)$. After expanding both in Fourier components, their product contains terms of the form $e^{i(k+G_n)x}$. This represents the potential coupling a wavefunction component with wavevector $k$ to one with wavevector $k+G_n$.

Let's look at the following simulation to make this more concrete.

### Scattering

![Wavepacket scattering](/assets/img/nfe-wavepacket-scattering.gif)

*A wave packet built from components near $k=\pi/a$ encounters a potential $V(x)$ built from Fourier components around $-2\pi/a$.*

The simulation shows a wave packet formed by superposing basis functions $e^{ikx}$ near $k=\pi/a$ as it encounters a periodic potential $V(x)$. The potential contains the Fourier components $e^{\pm iG_1x}$, where $G_1=2\pi/a$.

As time passes, the packet moving to the right encounters the potential and is mostly reflected back in the opposite direction, along $-x$. In $k$-space, the distribution initially concentrated near $k=+\pi/a$ mostly shifts to $k-G_1=-\pi/a$.

This happens because the $e^{-iG_1x}$ component of $V(x)$ multiplies the incident plane-wave components $e^{ikx}$, coupling them to components with wavevectors $k-G_1$:

$$
k=\frac{\pi }{a}\quad \longrightarrow \quad k'=\frac{\pi }{a}-\frac{2\pi }{a}=-\frac{\pi }{a}
$$

This is **scattering** in a crystal.

Now let's return to the equation. When we collect all the contributions to the $e^{ik'x}$ component after interaction with $V(x)$, several possibilities arise:

$$
\text{Unchanged: wave-packet component }e^{ik'x}\rightarrow e^{ik'x}
$$

$$
+G_1\text{ shift: wave-packet component }e^{i(k'-G_1)x}\times V(x)\text{ component }e^{iG_1x}\rightarrow e^{ik'x}
$$

$$
-G_1\text{ shift: wave-packet component }e^{i(k'+G_1)x}\times e^{-iG_1x}\rightarrow e^{ik'x}
$$

And so on. Together, all these contributions determine the coefficient $c_{k'}$ of the $e^{ik'x}$ component.

That is the meaning of this equation:

$$
\frac{\hbar ^2k'^2}{2m}c_{k'}+\sum _{n=-\infty }^{\infty }V_nc_{k'-G_n}=Ec_{k'}
$$

## The central equation

Now we need to solve it. If we collect the coefficients whose wavevectors differ from $k'$ by reciprocal-lattice vectors $G$, we can write the equations in matrix form:

$$
\begin{pmatrix}\ddots &\vdots &\vdots &\vdots &\ddots \\\cdots &\frac{\hbar ^2(k'+G_{-1})^2}{2m}&V_{-1}&V_{-2}&\cdots \\\cdots &V_1&\frac{\hbar ^2k'^2}{2m}&V_{-1}&\cdots \\\cdots &V_2&V_1&\frac{\hbar ^2(k'+G_1)^2}{2m}&\cdots \\\ddots &\vdots &\vdots &\vdots &\ddots \end{pmatrix}\begin{pmatrix}\vdots \\c_{k'+G_{-1}}\\c_{k'}\\c_{k'+G_1}\\\vdots \end{pmatrix}=E\begin{pmatrix}\vdots \\c_{k'+G_{-1}}\\c_{k'}\\c_{k'+G_1}\\\vdots \end{pmatrix}
$$

The diagonal entries are the kinetic energies of the individual plane-wave components. The off-diagonal entries are Fourier coefficients of $V(x)$, representing interactions between the original basis functions $e^{ikx}$.

By diagonalizing this matrix, we can find a new set of independent eigenstates and their corresponding energy eigenvalues. The idea of eigenmodes keeps extending into new settings!

For a review of finding eigenstates and eigenvalues through diagonalization, see [Vibration Modes](https://oasisforhaanee.github.io/vibration-modes/).

The resulting eigenvalue $E$ is the energy of an eigenstate labeled by $k'$. This eigenstate is the electron's **Bloch state** in the crystal.

Using the coefficients $c_{k'+G}$ obtained by diagonalizing the matrix, we can write the Bloch state as:

$$
\psi _{k'}(x)=\sum _G^{\ }c_{k'+G}e^{i(k'+G)x}=e^{ik'x}\sum _G^{\ }c_{k'+G}e^{iGx}=e^{ik'x}u_{k'}(x)
$$

The sum over $G$ is a Fourier series and therefore defines a function with period $a$.

## Energy bands

An energy-band diagram plots the energies of these diagonalized eigenstates—the Bloch states—against their corresponding $k$ values.

To simplify the calculation, let's neglect higher Fourier components of the potential and retain only the $n=\pm1$ terms. We will also assume $V_1=V_{-1}$:

$$
V(x)=V_1e^{iG_1x}+V_{-1}e^{-iG_1x}\quad (V_1=V_{-1})=2V_1\cos \left(2G_1x\right)
$$

Let's apply this potential to the central equation:

$$
\frac{\hbar ^2k'^2}{2m}c_{k'}+\sum _{n=-\infty }^{\infty }V_nc_{k'-G_n}=Ec_{k'}
$$

$$
\frac{\hbar ^2k'^2}{2m}c_{k'}+V_{-1}c_{k'+G_1}+V_{+1}c_{k'-G_1}=Ec_{k'}
$$

Writing this in matrix form gives:

$$
\begin{pmatrix}\frac{\hbar ^2(k'-G_1)^2}{2m}&V_{-1}&0\\V_1&\frac{\hbar ^2k'^2}{2m}&V_{-1}\\0&V_1&\frac{\hbar ^2(k'+G_1)^2}{2m}\end{pmatrix}\begin{pmatrix}c_{k'-G_1}\\c_{k'}\\c_{k'+G_1}\end{pmatrix}=E\begin{pmatrix}c_{k'-G_1}\\c_{k'}\\c_{k'+G_1}\end{pmatrix}
$$

We will diagonalize this matrix to find the energy eigenvalues $E$. To understand the next step, we need the idea of **perturbation theory**. If it is unfamiliar, please read [Perturbation Theory and the Energy Band Gap in the Nearly-Free-Electron Model](https://oasisforhaanee.github.io/nearly-free-electron-perturbation-and-band-gap/) first.

Perturbation theory tells us that when the diagonal energies are well separated, a weak off-diagonal coupling produces only small shifts in the eigenvalues. We will therefore focus on the boundary $k'=-\pi/a$, where the free-electron states with wavevectors $k'$ and $k'+G_1$ become **degenerate**.

The state with wavevector $k'-G_1$ has a substantially different energy and makes a smaller contribution here, so we can reduce the problem to a $2\times2$ matrix:

$$
\begin{pmatrix}\frac{\hbar ^2k'^2}{2m}-E&V_{-1}\\V_1&\frac{\hbar ^2(k'+G_1)^2}{2m}-E\end{pmatrix}\begin{pmatrix}c_{k'}\\c_{k'+G_1}\end{pmatrix}=E\begin{pmatrix}c_{k'}\\c_{k'+G_1}\end{pmatrix}
$$

Moving the right-hand side to the left gives the characteristic equation:

$$
\det \begin{pmatrix}\frac{\hbar ^2k'^2}{2m}-E&V_{-1}\\V_1&\frac{\hbar ^2(k'+G_1)^2}{2m}-E\end{pmatrix}=0
$$

The behavior of this determinant differs depending on whether $k'$ is near $-\pi/a$.

### 1. Away from $k'=-\pi/a$

Solving the eigenvalue equation gives the approximate energies:

$$
E_1,\ E_2\approx \frac{\hbar ^2k'^2}{2m},\quad \frac{\hbar ^2(k'+G_1)^2}{2m}
$$

The off-diagonal coupling produces very little splitting of the eigenvalues.

### 2. Near $k'=-\pi/a$

At the boundary, $G_1=2\pi/a$ gives $k'+G_1=+\pi/a$, so the two free-electron energies are exactly equal:

$$
\frac{\hbar ^2k'^2}{2m}=\frac{\hbar ^2(k'+G_1)^2}{2m}
$$

Solving the characteristic equation for $E_1$ and $E_2$ now gives an appreciable splitting due to the off-diagonal terms $V_1$ and $V_{-1}$:

$$
E_1=\frac{\hbar ^2k'^2}{2m}-V_1
$$

$$
E_2=\frac{\hbar ^2(k'+G_1)^2}{2m}+V_1
$$

The following plot compares the free-electron energy bands, shown as dashed lines, with the NFE bands, shown as solid lines. Notice how the bands separate sharply near the zone boundaries at $\pm\pi/a$.

![Band gap](/assets/img/nfe-band-gap.png)

## What does the band gap mean physically?

So what does this band gap actually mean? Up to this point, we have followed the mathematics. Now let's connect it to the physical picture.

As discussed above, the gap ultimately comes from the potential $V(x)$. This potential is periodic with period $a$ and can be expressed as a Fourier series. Its Fourier components couple the plane-wave components of the electron's wavefunction through scattering.

When a free-electron wave encounters a crystalline potential, we can think in terms of repeated transmission and scattering. The stationary combination of those components is a Bloch state. The following graph marks two Bloch states at $k=0.8\pi/a$.

![Bloch k 08 energy](/assets/img/nfe-bloch-k-08-energy.png)

*The positions of two Bloch states at $k=0.8\pi/a$ on the $E$–$k$ diagram.*

The animation below shows the first Bloch state. Its scattered component has a smaller amplitude than its transmitted component, so their sum appears to travel forward. The transmitted component has wavevector $k=0.8\pi/a$, while the scattered component has wavevector $k-G_1=-1.2\pi/a$.

![Bloch k 08 lower](/assets/img/nfe-bloch-k-08-lower.gif)

For the second Bloch state, the scattered component has a larger amplitude than the transmitted component. The resulting Bloch wave appears to travel backward.

![Bloch k 08 upper](/assets/img/nfe-bloch-k-08-upper.gif)

In the free-electron limit, these two eigenstates were pure plane waves with wavevectors $k=0.8\pi/a$ and $k=-1.2\pi/a$. The $e^{-iG_1x}$ and $e^{+iG_1x}$ terms of the periodic potential mix them to form two new eigenstates.

In the first case, a component with $k=-1.2\pi/a$ is mixed into the predominantly $k=0.8\pi/a$ state. In the second, a component with $k=0.8\pi/a$ is mixed into the predominantly $k=-1.2\pi/a$ state. The two Bloch states are well separated in energy because they originate from free-electron states with these different wavevectors.

Now let's look near $k=\pi/a$, where the band gap opens.

![Zone boundary energies](/assets/img/nfe-zone-boundary-energies.png)

*The positions of two Bloch states near $k=\pi/a$.*

At the Brillouin-zone boundary $k=\pi/a$, the transmitted component $e^{i\pi x/a}$ and the scattered component $e^{-i\pi x/a}$ have exactly the same free-electron energy. Unlike the case at $k=0.8\pi/a$, the two components now mix equally, in a one-to-one ratio.

The resulting Bloch states therefore take the form of **standing waves**, rather than traveling in either direction.

![Zone boundary lower](/assets/img/nfe-zone-boundary-lower.gif)

There is still a difference between these two Bloch states. In the state shown above, the probability density is concentrated where $V(x)$ is low.

![Zone boundary upper](/assets/img/nfe-zone-boundary-upper.gif)

In this state, the probability density is concentrated where $V(x)$ is high.

Naturally, a state that places more electron probability in regions of higher potential has a higher energy.

At the Brillouin-zone boundaries, $k=\pm\pi/a$, the two standing waves therefore distribute the electron differently between high- and low-potential regions. Their energies split by $2\lvert V_1\rvert$, opening a band gap.

In this post, we explored the NFE model, the scattering mechanism of electron wavefunctions in a crystal, and how it leads to a band gap. The central equation will appear again in other posts, so some of the discussion may overlap. It is important enough that I hope you will take the time to understand it before moving on.

We also saw just how important periodicity is!

I hope everyone enjoys the end of the year and brings 2026 to a happy close.

This concludes the post. Thank you for taking the time to read it in full.

*This post reflects my own understanding and may contain errors. Questions are always welcome, so please feel free to ask.*
