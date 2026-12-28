---
layout: post
title: "Vibration Modes in Silicon's First Brillouin Zone"
date: 2026-12-05
categories: [solid-state-physics]
tags: [Silicon, Brillouin Zone, Phonons, Acoustic Modes, Optic Modes, Dispersion]
description: "Silicon's primitive cell, its six vibration branches, and how high-symmetry paths turn a three-dimensional Brillouin zone into a phonon dispersion diagram."
usemathjax: true
comments: true
---

In this post, let's explore silicon's first Brillouin zone (1st BZ): what its acoustic and optic modes and band diagrams look like, and the ideas behind them. If acoustic and optic modes are unfamiliar, please read [Vibration Modes](https://oasisforhaanee.github.io/vibration-modes/) first.

## Silicon's unit cell

Silicon has a diamond structure built on an FCC lattice. It looks like this:

![Crystal conventional cell](/assets/img/silicon-bz-crystal-conventional-cell.png)

*Silicon's crystal structure (left) and conventional unit cell (right).*

The structure on the right looks just like diamond, doesn't it? However, this is not the smallest repeating unit. It is a unit cell chosen for convenience, which is why we call it the **conventional unit cell**.

The smallest repeating unit of silicon is shown below.

![Conventional primitive cell](/assets/img/silicon-bz-conventional-primitive-cell.png)

*Silicon's conventional unit cell (left) and primitive unit cell (right).*

Silicon's smallest repeating cell contains two atoms. We call this the **primitive unit cell**.

To understand silicon's vibration modes, we first need to see what its structure looks like in three-dimensional $k$-space.

Let's start with the reciprocal lattice. Silicon consists of an FCC lattice with basis atoms, so its reciprocal lattice has the BCC form associated with FCC. I plan to discuss the role of the basis in a future post on structure factors. For now, it is enough to understand that silicon's reciprocal lattice is BCC.

For why the reciprocal lattice of FCC is BCC, see [The Reciprocal Lattice of FCC](https://oasisforhaanee.github.io/fcc-reciprocal-lattice/).

Silicon's three-dimensional reciprocal lattice therefore has a BCC arrangement. Taking a fundamental region that removes the repetition gives the first Brillouin zone, with the following truncated-octahedron shape.

![First bz](/assets/img/silicon-bz-first-bz.png)

*Silicon's first Brillouin zone in $k$-space.*

## Acoustic and optic modes near $k=0$

As discussed in the acoustic-mode explanation, silicon is a diatomic vibration system: it has two atoms per primitive unit cell. Of course, its motion is three-dimensional rather than one-dimensional. The number of branches is therefore $3p$, with $p=2$, giving six in total.

The GIF below shows the motion of each mode.

![Six gamma modes](/assets/img/silicon-bz-six-gamma-modes.gif)

*Acoustic modes (top three) and optic modes (bottom three).*

Can you see the in-phase acoustic motion and out-of-phase optic motion of the blue and red atoms in each primitive cell? The diatomic nature of the system is clear.

Now let's take a rough look at wave propagation near $k=0$. The following animation shows the longitudinal modes: the longitudinal acoustic wave above and the longitudinal optic wave below.

![Longitudinal wavepacket](/assets/img/silicon-bz-longitudinal-wavepacket.gif)

*Longitudinal wave packets near $k=0$: longitudinal acoustic (LA) mode above and longitudinal optic (LO) mode below.*

For the acoustic modes near $k=0$, superposing nearby modes whose unit-cell vibrations differ by the small phase factor $e^{ika}$ produces a packet with a noticeable group velocity. In the optic case, even after superposition, the group velocity remains close to zero—and in the example it is slightly negative.

Also, unlike the acoustic mode with its very low angular frequency $\omega$, the optic mode has a much higher frequency because of the out-of-phase motion within each unit cell.

Next, let's look at transverse modes near $k=0$. Transverse modes generally have lower angular frequencies here. In a longitudinal wave, the displacement and compression are along the propagation direction, whereas in a transverse wave the displacement is perpendicular to it. The stronger restoring response in the longitudinal case gives a higher frequency at the same $k$.

![Transverse wavepacket](/assets/img/silicon-bz-transverse-wavepacket.gif)

*Transverse wave packets near $k=0$: transverse acoustic (TA) mode above and transverse optic (TO) mode below.*

Again, the acoustic packet has an appreciable group velocity, while the optic packet has a small negative group velocity close to zero. The transverse acoustic packet also has a somewhat lower group velocity than the longitudinal one: the values shown are 0.60 and 0.63, respectively. As mentioned above, the stronger restoring response in the longitudinal case produces a slightly larger increase of $\omega$ with $k$.

Now let's examine the dispersion relations of the LA, TA, LO, and TO modes in silicon's reciprocal space. The following diagram shows the directions of high-symmetry points in its first BZ.

![Symmetry points](/assets/img/silicon-bz-symmetry-points.png)

*High-symmetry points of silicon's reciprocal lattice, shown in $k$-space.*

## Following directions through the first BZ

Just as we plotted a one-dimensional $\omega$–$k$ dispersion earlier, we will examine one-dimensional paths through this three-dimensional first BZ. Showing every frequency value over a three-dimensional $k$-space would require an additional dimension. Instead, we plot the dispersion along paths connecting high-symmetry points and join those segments together.

First, let's look at the $k$ direction from $\Gamma$ to X, along $[100]$. Both optic and acoustic modes can propagate along this direction—the $x$-axis. Each has two transverse polarizations, along $y$ and $z$, and one longitudinal polarization, along $x$. That gives six branches altogether.

Vibrations along $[100]$ refer to motion in a system arranged along that direction, much as we examined a chain of atoms along the $x$-axis in the acoustic- and optic-mode discussion.

![100 lattice translation](/assets/img/silicon-bz-100-lattice-translation.gif)

*The oscillator arrangement along the $[100]$ direction of the conventional cell.*

![100 la lo](/assets/img/silicon-bz-100-la-lo.gif)

*Silicon's LA and LO modes near $k=0$ along $[100]$.*

![100 ta to](/assets/img/silicon-bz-100-ta-to.gif)

*Silicon's TA and TO modes near $k=0$ along $[100]$.*

Now let's look at vibrations along $[111]$.

![111 lattice translation](/assets/img/silicon-bz-111-lattice-translation.gif)

*The oscillator arrangement along $[111]$.*

![111 la lo](/assets/img/silicon-bz-111-la-lo.gif)

*Silicon's LA and LO modes near $k=0$ along $[111]$.*

![111 ta to](/assets/img/silicon-bz-111-ta-to.gif)

*Silicon's TA and TO modes near $k=0$ along $[111]$.*

## Reading the phonon dispersion diagram

There are many $k$-points throughout the volume of silicon's first BZ. At each $k$, there are six eigenmodes: one LA, one LO, two TA, and two TO. If periodic boundary conditions give us $N$ allowed $k$-points in the first BZ, there are $6N$ eigenmodes in total.

Rather than trying to display all those modes at once, we plot the $\omega$–$k$ dispersion along high-symmetry directions such as $[100]$, $[110]$, and $[111]$, arranging the results as a band diagram.

The following graph illustrates this.

![Phonon dispersion](/assets/img/silicon-bz-phonon-dispersion.png)

*A $\omega$–$k$ dispersion relation with six branches. Six modes exist at each $k$.*

Starting at the $\Gamma$ point $(0,0,0)$ and moving along $[100]$, the LA mode has a higher $\omega$ than the TA modes at the same $k$. As discussed above, the longitudinal vibration experiences a stronger restoring response than the transverse vibration. Its group velocity $v_g$ is therefore larger here as well. The optic branches above sit on the opposite side from the acoustic branches, much as they did in the diatomic-chain example.

Notice that several modes along $[100]$ overlap at the same $k$. In particular, the two TA branches coincide because the $y$ and $z$ transverse directions have equivalent symmetry for propagation along $x$. Other coincident branches can likewise reflect symmetry.

What the band diagram represents is the dispersion along selected paths, illustrated by the red and blue lines below. It does not show the eigenmodes throughout the entire volume of the first BZ.

![Symmetry directions](/assets/img/silicon-bz-symmetry-directions.png)

*The diagram shows 26 red rays from the center—six along $[100]$, eight along $[111]$, and twelve along $[110]$—and 24 blue segments on the surface. The band plot represents dispersion along symmetry paths of this kind.*

In this post, we explored silicon's first BZ and its optic and acoustic modes, then examined what a band diagram along high-symmetry paths actually means. Such a diagram does not show the dispersion at every $k$-point: it uses symmetry to display selected paths.

To understand how vibration frequencies are distributed over the full three-dimensional volume, we need the **density of states (DOS)**, which tells us how densely modes are packed into each frequency interval. I will continue with that topic in the next post.

This concludes the post. Thank you for taking the time to read it in full.

*This post reflects my own understanding and may contain errors. Questions are always welcome, so please feel free to ask.*
