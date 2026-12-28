---
layout: post
title: "Phonons (4): Optic and Acoustic Modes"
date: 2026-12-03
categories: [solid-state-physics]
tags: [Phonons, Lattice Vibrations, Acoustic Modes, Optic Modes, Group Velocity]
description: "Diatomic-chain dispersion, the motion within a unit cell, and how acoustic and optic modes differ in group velocity and heat transport."
usemathjax: true
comments: true
---

In this post, let's explore optic and acoustic modes. If eigenmodes and lattice vibrations are unfamiliar, please read the following posts first:

- [Vibration Modes](https://oasisforhaanee.github.io/vibration-modes/)
- [Phonons (1): Lattice Vibration](https://oasisforhaanee.github.io/phonons-1-lattice-vibration/) — an introduction to lattice vibrations

Let's begin!

## Diatomic 1D vibration system

In the lattice-vibration post, we considered a monatomic chain. This time, we will consider a diatomic chain: a periodic system in which two oscillators are connected by springs with different spring constants, as shown below.

![Diatomic chain](/assets/img/phonons-4-diatomic-chain.png)

Let $u_n(t)$ denote the displacement of the particle with mass $M_1$, and $v_n(t)$ that of the particle with mass $M_2$. Although I have labeled the masses separately, the expressions become rather complicated, so let's assume $M_1=M_2=M$. Writing down the equation of motion for each particle gives:

$$
M\frac{d^2u_n}{dt^2}=K_1(v_n-u_n)+K_2(v_{n-1}-u_n)
$$

$$
M\frac{d^2v_n}{dt^2}=K_1(u_n-v_n)+K_2(u_{n+1}-v_n)
$$

For this lattice with period $a$, substitute plane-wave solutions for $u_n(t)$ and $v_n(t)$:

$$
u_n(t)=A_1e^{i(kna-\omega t)},\qquad v_n(t)=A_2e^{i(kna-\omega t)}
$$

This means that, in an eigenmode, the particles labeled $M_1$ and $M_2$ share the same frequency, with their phases depending on position.

Substituting these solutions into the equations of motion gives:

$$
-M\omega ^2A_1=K_1(A_2-A_1)+K_2(A_2e^{-ika}-A_1)
$$

$$
-M\omega ^2A_2=K_1(A_1-A_2)+K_2(A_1e^{ika}-A_2)
$$

We can write this as a matrix eigenvalue equation:

$$
\begin{pmatrix}\frac{K_1+K_2}{M}&-\frac{K_1+K_2e^{-ika}}{M}\\-\frac{K_1+K_2e^{ika}}{M}&\frac{K_1+K_2}{M}\end{pmatrix}\begin{pmatrix}A_1\\A_2\end{pmatrix}=\omega ^2\begin{pmatrix}A_1\\A_2\end{pmatrix}
$$

Here $\omega^2$ appears as the eigenvalue. The matrix contains the terms from our equations of motion, including off-diagonal terms representing the interaction. By diagonalizing it, we can transform the system into mutually orthogonal modes.

To do that, let's use the condition that the determinant is zero. Move the right-hand side to the left and calculate the determinant:

$$
\det \begin{pmatrix}\frac{K_1+K_2}{M}-\omega ^2&-\frac{K_1+K_2e^{-ika}}{M}\\-\frac{K_1+K_2e^{ika}}{M}&\frac{K_1+K_2}{M}-\omega ^2\end{pmatrix}=0
$$

The expressions become a little messy from here, but it is just algebra. Try working through it once; you do not need to memorize every step. Expanding the determinant and applying the quadratic formula gives $\omega$ as a function of $k$:

$$
\left(\frac{K_1+K_2}{M}-\omega ^2\right)^2-\frac{(K_1+K_2e^{-ika})(K_1+K_2e^{ika})}{M^2}=0
$$

$$
\omega ^4-\frac{2(K_1+K_2)}{M}\omega ^2+\frac{4K_1K_2}{M^2}\sin ^2\left(\frac{ka}{2}\right)=0
$$

$$
\omega _{\pm }^2(k)=\frac{1}{M}\left(K_1+K_2\pm \sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}\right)
$$

$$
\omega _{\pm }(k)=\sqrt{\frac{K_1+K_2}{M}\pm \frac{1}{M}\sqrt{(K_1+K_2)^2-4K_1K_2\sin ^2\left(\frac{ka}{2}\right)}}
$$

The result looks rather complicated. Writing the two frequency branches separately gives:

$$
\omega _+(k)=\sqrt{\frac{1}{M}\left(K_1+K_2+\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}\right)}\quad
$$

$$
\omega _-(k)=\sqrt{\frac{1}{M}\left(K_1+K_2-\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}\right)}
$$

$$
\left(K1\ge K2\right)
$$

Here we take $K_1\ge K_2$.

Plotting these expressions gives the following $\omega$–$k$ dispersion relation:

![Dispersion](/assets/img/phonons-4-dispersion.png)

The lower blue curve represents $\omega_-(k)$, and the upper red curve represents $\omega_+(k)$. We call the upper red branch the **optic mode** and the lower blue branch the **acoustic mode**. Every point on these curves corresponds to an eigenmode. These are the mutually orthogonal modes obtained by diagonalizing the interaction terms.

## Why do the branches have this shape?

Why do these rather unexpected curves appear? The acoustic branch has a dispersion similar to the monatomic chain we solved in the lattice-vibration post. But what is that optic branch above it? To understand this, let's first look at how the modes move for different values of $k$.

### 1. $k=0$

![K zero modes](/assets/img/phonons-4-k-zero-modes.gif)

*Optic mode (top) and acoustic mode (bottom) at $k=0$.*

The animation above shows the optic and acoustic modes at $k=0$. Neither mode has a phase change from cell to cell, and the acoustic mode appears not to move at all. Rather than thinking only of the lack of motion in this animation, picture the acoustic displacement pattern as all the atoms moving together in phase.

Doesn't this look like the in-phase and out-of-phase motions of coupled pendulums, corresponding to the acoustic and optic modes?

### 2. $k=\pi/(2a)$

![K pi over 2a modes](/assets/img/phonons-4-k-pi-over-2a-modes.gif)

Here are the optic and acoustic vibrations at $k=\pi/(2a)$.

### 3. $k=\pi/a$

![K pi over a modes](/assets/img/phonons-4-k-pi-over-a-modes.gif)

Here are the optic and acoustic modes at $k=\pi/a$.

We can view this as a periodic system by treating each pair of particles as one unit cell.

![Unit cells](/assets/img/phonons-4-unit-cells.png)

Once we view the system as repeating unit cells, we can think of it in terms of harmonic motion between those cells.

![Effective chain](/assets/img/phonons-4-effective-chain.png)

As in a monatomic chain, the cells oscillate at the same eigenfrequency $\omega$, with a phase factor $e^{ika}$ between neighboring cells. The effective spring constant is not simply $K_2$: because there is also motion inside each cell, we use a corrected value, $K_{\mathrm{eff}}$.

![Effective monatomic motion](/assets/img/phonons-4-effective-monatomic-motion.gif)

What happens to the vibration inside each unit cell?

We can find out from the ratio between $u_n(t)$ and $v_n(t)$. Earlier, we wrote the solutions to the equations of motion as:

$$
u_n(t)=A_1e^{i(kna-\omega t)},\qquad v_n(t)=A_2e^{i(kna-\omega t)}
$$

Their ratio describes the internal vibration pattern of the unit cell. Because the two displacements belong to the same eigenmode, they share the same $\omega$. Let's return to the eigenvalue equation with $M_1=M_2=M$:

$$
\begin{pmatrix}\frac{K_1+K_2}{M}&-\frac{K_1+K_2e^{-ika}}{M}\\-\frac{K_1+K_2e^{ika}}{M}&\frac{K_1+K_2}{M}\end{pmatrix}\begin{pmatrix}A_1\\A_2\end{pmatrix}=\omega ^2\begin{pmatrix}A_1\\A_2\end{pmatrix}
$$

Now substitute the frequencies $\omega_+$ and $\omega_-$ that we found earlier to determine the relation between $A_1$ and $A_2$.

First, substituting the acoustic-mode frequency $\omega_-$ gives:

$$
\begin{pmatrix}\frac{K_1+K_2}{M}-\omega ^2&-\frac{K_1+K_2e^{-ika}}{M}\\-\frac{K_1+K_2e^{ika}}{M}&\frac{K_1+K_2}{M}-\omega ^2\end{pmatrix}\begin{pmatrix}A_1\\A_2\end{pmatrix}=\begin{pmatrix}0\\0\end{pmatrix}
$$

$$
\omega _-(k)=\sqrt{\frac{1}{M}\left(K_1+K_2-\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}\right)}
$$

$$
\begin{pmatrix}\frac{\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}}{M}&-\frac{K_1+K_2e^{-ika}}{M}\\-\frac{K_1+K_2e^{ika}}{M}&\frac{\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}}{M}\end{pmatrix}\begin{pmatrix}A_1\\A_2\end{pmatrix}=\begin{pmatrix}0\\0\end{pmatrix}
$$

$$
\frac{A_2}{A_1}=\frac{\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}}{K_1+K_2e^{-ika}}
$$

This amplitude ratio tells us how the atoms move inside a unit cell. At $k=\pi/a$, with the spring constants ordered as above, the ratio $A_2/A_1$ is 1; it is also 1 at $k=0$. This shows the in-phase character of the acoustic mode at those points.

For $k$ between 0 and $\pi/a$, however, things look a little different. Understanding this involves some complex-number analysis, which I have not covered yet; I would like to return to it in a later post.

First, the complex amplitudes $A_1$ and $A_2$ have the same magnitude, as the following expression shows:

$$
\left|\frac{A_2}{A_1}\right|=\frac{\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}}{\left|K_1+K_2e^{-ika}\right|}=\frac{\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}}{\sqrt{(K_1+K_2\cos ka)^2+(-K_2\sin ka)^2}}=1
$$

We can represent this on the complex plane as follows:

![Complex amplitude ratio](/assets/img/phonons-4-complex-amplitude-ratio.png)

*The numerator is the magnitude shown in green; the denominator is the complex number at the end of the red line.*

The picture shows a real magnitude and a complex number with that same magnitude, rotated through a phase angle $\Delta\phi$. In equation form, the denominator on the left is the numerator's magnitude multiplied by $e^{-i\Delta\phi}$:

$$
K_1+K_2e^{-ika}=\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}\, e^{-i\Delta \phi }
$$

Now substitute this expression into the denominator of the amplitude ratio $A_2/A_1$. The square-root factors in the numerator and denominator cancel:

$$
\frac{A_2}{A_1}=\frac{\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}}{\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}\, e^{-i\Delta \phi }}=\frac{1}{e^{-i\Delta \phi }}=e^{i\Delta \phi }
$$

In other words, the two atoms inside an acoustic-mode unit cell oscillate at the same frequency $\omega_-$, with a phase difference $\Delta\phi$. Their amplitudes also have the same magnitude.

For the optic mode, we instead substitute $\omega_+$:

![Optic mode motion](/assets/img/phonons-4-optic-mode-motion.gif)

At $k=0$ and $k=\pi/a$, the ratio $A_2/A_1$ is $-1$, giving out-of-phase motion. Between those points, the phase factor has the opposite sign from the acoustic case. We still have the out-of-phase pattern, but with an additional phase offset between the two atoms:

$$
\frac{A_2}{A_1}=-\frac{\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}}{\sqrt{K_1^2+K_2^2+2K_1K_2\cos (ka)}\, e^{-i\Delta \phi }}=-e^{i\Delta \phi }=e^{i(\Delta \phi +\pi )}
$$

## Normal modes of coupled pendulums

Looking at this, I thought it was very similar to the separation into normal modes that we discussed for coupled pendulums.

See [Eigenmodes](https://oasisforhaanee.github.io/eigenmodes/) for the earlier explanation of coupled-pendulum normal modes.

![Coupled pendulum modes](/assets/img/phonons-4-coupled-pendulum-modes.gif)

*The mode with frequency $\omega_1$ (left) and the mode with frequency $\omega_2$ (right).*

As discussed in that post, connecting two pendulums with a spring gives two normal modes: an in-phase mode and an out-of-phase mode.

The diatomic vibration system above can be represented equivalently by the following system:

![Coupled wall model](/assets/img/phonons-4-coupled-wall-model.png)

The walls move with phases that depend on $k$. Below are the optic and acoustic motions at $k=0$. The optic mode clearly shows the out-of-phase motion of the pendulum system, while the acoustic mode shows its in-phase motion.

![Wall optic k zero](/assets/img/phonons-4-wall-optic-k-zero.gif)

*Optic mode at $k=0$.*

![Wall acoustic k zero](/assets/img/phonons-4-wall-acoustic-k-zero.gif)

*Acoustic mode at $k=0$.*

At $k=0$, the behavior matched the pendulum system, but things are a little different when $k$ is nonzero.

Below is the motion of the walls at $k=0.55\pi/a$.

![Wall optic k 055](/assets/img/phonons-4-wall-optic-k-055.gif)

*Optic mode at $k=0.55\pi/a$.*

When $k$ is nonzero, there is also a phase difference between unit cells, so each cell is not a completely independent system. As we derived above, an additional phase difference $\Delta\phi$ appears.

From the perspective of coupled-pendulum modes, we can represent this diatomic vibration as two oscillators moving between walls. Their motion depends on how the walls move, and the system has two eigenvalues corresponding to in-phase and out-of-phase patterns. This appears as two different values of $\omega$ for each $k$.

## A unit cell containing $N$ atoms

Let's take this a step further. Suppose each unit cell contains $N$ oscillators. There are then $N$ eigenmode branches in one dimension, or $3N$ branches in three dimensions. These appear as separate branches in the $\omega$–$k$ dispersion relation, just as the optic and acoustic branches did above.

The acoustic modes correspond to atoms moving together in phase. In three dimensions, there are three such modes, associated with the $x$, $y$, and $z$ directions. The remaining $3N-3$ modes involve relative motion within the cell and are optic modes.

The following animation shows a graphene vibration system with two atoms in each parallelogram-shaped unit cell. In three dimensions, it has $3N=6$ modes. The top three show the in-phase acoustic modes; the bottom three show the out-of-phase optic modes. Since $k=0$, there is no phase difference between unit cells.

![Graphene gamma modes](/assets/img/phonons-4-graphene-gamma-modes.gif)

*The six vibration modes of graphene at $k=0$: three optic modes and three acoustic modes.*

![Graphene bloch wave](/assets/img/phonons-4-graphene-bloch-wave.gif)

*For nonzero $k$, the changing phase produces a propagating vibration.*

This shows how a periodic material can be analyzed by separating its motion into eigenmodes.

## Group velocity, $v_g$

The propagation of a physical quantity is related to group velocity. For why a wave packet's velocity is defined as $d\omega/dk$, see the Extra section of [Effective Mass](https://oasisforhaanee.github.io/effective-mass/).

Let's compare the group velocities of the acoustic and optic modes.

The definition of group velocity is:

$$
v_g=\frac{dw}{dk}
$$

The steeper the slope of the $\omega$–$k$ dispersion curve, the greater the propagation speed. Returning to our dispersion plot, we see that near $k=0$, the acoustic branch has a large group velocity, while the optic branch's group velocity tends to zero.

![Dispersion](/assets/img/phonons-4-dispersion.png)

Why is that?

To understand this, we first need the idea of a wave packet. A wave packet is, quite literally, a bundle of waves. Each individual mode is sinusoidal—more precisely, a plane wave—with a definite period. A plane wave extends throughout space, so by itself it does not show a localized disturbance being carried from one place to another.

For a wave packet to have a nonzero group velocity, neighboring waves in the superposition must differ in frequency.

For the background, see [Group Velocity](https://oasisforhaanee.github.io/group-velocity/).

As discussed in the group-velocity post, the speed of a wave packet is determined by its envelope. The envelope is described by:

$$
\cos \left(\frac{\Delta k\cdot x-\Delta w\cdot t}{2}\right)
$$

The propagation speed of this envelope is $\Delta\omega/\Delta k$. In other words, the larger the change in $\omega$ with $k$ between neighboring waves, the faster the envelope moves.

Let's look at an example: an acoustic mode close to $k=0$.

![Acoustic eigenmode](/assets/img/phonons-4-acoustic-eigenmode.gif)

We see a sinusoidal pattern propagating along the chain. This alone does not show us a localized packet of energy moving through the system.

Instead of using only this one mode near $k=0$, let's mix in a small contribution from neighboring modes. The waveform then changes into the following shape:

![Acoustic wavepacket](/assets/img/phonons-4-acoustic-wavepacket.gif)

Now it really looks as though something is being carried along, doesn't it? The green curve is the envelope, and its motion shows the transport of the packet's energy. Its propagation speed comes from the change in $\omega$ with $k$ between neighboring waves—that is, the slope $d\omega/dk$ of the dispersion curve.

Now compare this with an optic mode near $k=0$. Its envelope looks like this:

![Optical wavepacket](/assets/img/phonons-4-optical-wavepacket.gif)

The atoms move quickly, but the envelope barely moves; in fact, it progresses slightly backward. In this case, energy is not being transported.

Lattice vibrations are a major mechanism of heat transport, so a large group velocity means that vibrational energy can travel quickly. Acoustic modes have high group velocities and play a major role in thermal conductivity. Optic modes, by comparison, tend not to transport energy as effectively.

This suggests why systems with many atoms per unit cell may have lower thermal conductivity. If there are $N$ atoms in a unit cell, there are only three acoustic branches, while the number of optic branches is $3N-3$. The acoustic modes therefore account for a smaller share of all the modes.

In this post, we started with a diatomic vibration system, examined the characteristics of optic and acoustic modes, and dug a little deeper into their meaning. I hope a good understanding of these ideas helps build the intuition needed for more advanced topics.

This concludes the post. Thank you for taking the time to read it in full.

*This post reflects my own understanding and may contain errors. Questions are always welcome, so please feel free to ask.*
