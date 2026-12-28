---
layout: post
title: "The Fast Fourier Transform (FFT)"
date: 2026-12-28 18:41:09 +0900
categories: [mathematics]
tags: [Fourier Transform, Discrete Fourier Transform, FFT, Twiddle Factors]
description: How can we compute an eight-point DFT with 12 multiplications instead of 64? Let’s work through the FFT one pair of frequencies at a time.
usemathjax: true
comments: true
---

Last time, I wrote about the discrete Fourier transform (DFT). Today I want to look at the fast Fourier transform (FFT) and see how it gets around one drawback of computing the DFT directly.

If you haven’t read [The Discrete Fourier Transform (DFT)](/discrete-fourier-transform/) yet, I’d suggest starting there.

## The fast Fourier transform

The FFT gives us exactly the same result as the DFT. What makes it fast is a bit of math that saves us from doing the same calculations over and over.

Let’s briefly go over the DFT first. We took $N$ samples of a function $f(x)$ and wrote the Fourier integral in the form of an inner product. That gave us a sum that looks a lot like a Fourier series:

$$
F(k_m)=\sum _{n=0}^{N-1}f(x_n)\, e^{-i\frac{2mn}{N}\pi }\qquad (m=0,1,\dots ,N-1)
$$

This formula lets us approximate a continuous Fourier transform on a computer that works with discrete samples. But there’s a catch. Just look at how many multiplications we have to do!

Inside the sum, $n$ runs from $0$ to $N-1$. That’s $N$ multiplications. We have to do the whole thing for each of the $N$ values of $m$, so we end up with $N^2$ multiplications. As we take more samples to get a better approximation, the work grows with the square of the sample count.

The FFT uses the symmetry and periodicity of complex exponentials to bring that count down to roughly $(N/2)\log_2 N$. To get a feel for the scale, take $N=10^5$. A direct DFT takes $10^{10}$ multiplications, whereas the FFT estimate comes out to about 830,000. That’s a reduction by a factor of nearly 12,000!

How is that possible?

## Complex exponentials

$$
F(k_m)=\sum _{n=0}^{N-1}f(x_n)\, e^{-i\frac{2mn}{N}\pi }\qquad (m=0,1,\dots ,N-1)
$$

The factor multiplying $f(x_n)$ is a complex exponential. To keep things simple, let’s say we sampled $f(x)$ eight times, so $N=8$. Here’s what the exponential looks like on the complex plane for $m=1$.

![Eight complex exponentials around the unit circle, starting at n = 0](/assets/img/fft-8.png)

Starting at $n=0$, the points represent successive values of $e^{-i2n\pi/8}$. I want you to look at two pairs of indices: $n$ and $n+4$, then $n$ and $n+8$.

The points at $n$ and $n+4$ sit directly across the circle from each other. In other words, we get the value at $n+4$ just by putting a minus sign in front of the value at $n$.

What about $n$ and $n+8$? The graph doesn’t show $n=8$, but go another $45^\circ$ clockwise from $n=7$ and you’ll land right back at $n=0$. The same goes for every other point. At $n+8$, we get exactly the same value as at $n$, sign and all.

That’s because complex exponentials satisfy these identities:

$$
e^{2\pi i n+i\pi}=-1
$$

$$
e^{2\pi i n}=1
$$

$$
\left(n\in\mathbb{Z}\right)
$$

These two properties are the key to the FFT. Before we get into the algebra, let’s get a feel for how they work with an example.

Here’s the complex exponential in the DFT for $m=1$:

![Complex exponential for m = 1](/assets/img/fft-12.png)

$e^{-i2n\pi/8}$ as $n$ varies, with $m=1$.

Now let’s try $m=5$:

![Complex exponential for m = 5](/assets/img/fft-14.png)

$e^{-i10n\pi/8}$ as $n$ varies, with $m=5$.

The two plots look different, but compare them one point at a time. For even indices, $n=0,2,4,6$, the values are identical. For odd indices, $n=1,3,5,7$, they’re negatives of each other.

Let’s write down the DFT again for $N=8$:

$$
F(k_m)=\sum _{n=0}^7f(x_n)\, e^{-i\frac{2mn}{8}\pi }\qquad (m=0,1,\dots ,7)
$$

If we were computing the DFT directly, we’d do two separate calculations for $m=1$ and $m=5$ to get $F(k_1)$ and $F(k_5)$. Instead, let’s split the sum into even and odd indices:

$$
F(k_m)=\sum _{n=0,2,4,6\ }^{\ }f(x_n)\, e^{-i\frac{2mn}{8}\pi }+\sum _{\ n=1,3,5,7}^{\ }f(x_n)\, e^{-i\frac{2mn}{8}\pi }
$$

For $m=1$, we evaluate the two sums and add them to get $F(k_1)$.

But for $m=5$, why start over? We just saw that the exponential stays the same at even indices and changes sign at odd ones. So we can use the two sums we already worked out for $m=1$:

$$
F(k_5)=\sum _{n=0,2,4,6\ }^{\ }f(x_n)\, e^{-i\frac{2n}{8}\pi }-\sum _{\ n=1,3,5,7}^{\ }f(x_n)\, e^{-i\frac{2n}{8}\pi }
$$

We’ve got both answers. Add the sums to get $F(k_1)$, or subtract the second from the first to get $F(k_5)$. The FFT takes this idea as far as it’ll go.

## The twiddle factor

Let’s give the complex exponential a name and some shorthand. We’ll call it the *twiddle factor*:

$$
W_N^m=e^{-i\frac{2m}{N}\pi }
$$

It satisfies the following identities:

$$
W_N^{m+\frac{N}{2}}=e^{-i\frac{2m}{N}\pi }\cdot e^{-i\pi }=-W_N^m
$$

$$
W_N^{m+N}=e^{-i\frac{2m}{N}\pi }\cdot e^{-2i\pi }=W_N^m
$$

## Eight-point FFT, stage 1

$$
F(k_m)=\sum _{n=0}^7f(x_n)\, e^{-i\frac{2mn}{8}\pi }
$$

That’s our original DFT. Let’s split it into even and odd terms:

$$
F(k_m)=\sum _{n'=0}^3f(x_{2n'})\, e^{-i\frac{2m(2n')}{8}\pi }+\sum _{n'=0}^3f(x_{2n'+1})\, e^{-i\frac{2m(2n'+1)}{8}\pi }
$$

We’ve written $n=2n'$ in the first sum and $n=2n'+1$ in the second. So the first sum picks up samples $0,2,4,6$, and the second picks up samples $1,3,5,7$.

To make the exponentials inside the sums match, let’s pull $e^{-i2m\pi/8}$ out of the second sum and write it as $W_8^m$. We’ll call the sum over the even samples $E(m)$ and the one over the odd samples $O(m)$.

$$
F(k_m)=\underbrace{\sum _{n'=0}^3f(x_{2n'})\, e^{-i\frac{2mn'}{4}\pi }}_{E(m)}+W_8^m\underbrace{\sum _{n'=0}^3f(x_{2n'+1})\, e^{-i\frac{2mn'}{4}\pi }}_{O(m)}
$$

What happens if we replace $m$ with $m+4$ in $E(m)$? The sample $f(x_{2n'})$ doesn’t change. The exponential picks up a factor of $e^{-2\pi i n'}$, which is just 1 for every integer $n'$. The same thing happens in $O(m)$.

$$
E(m+4)=E(m)\qquad O(m+4)=O(m)
$$

The twiddle factor $W_8^m$, on the other hand, changes sign, just as we saw on the complex plane:

$$
W_8^{m+4}=e^{-i\frac{2\left(m+4\right)}{8}\pi }=e^{-i\frac{2m}{8}\pi }\cdot e^{-i\pi }=-W_8^m
$$

Plugging in $m=0,1,2,3$ gives us a pairing between the first four outputs and the last four:

$$
F(k_m)=E(m)+W_8^mO(m),\qquad F(k_{m+4})=E(m)-W_8^mO(m)
$$

$$
F(k_0)=E(0)+W_8^0O(0),\qquad F(k_4)=E(0)-W_8^0O(0)
$$

$$
F(k_1)=E(1)+W_8^1O(1),\qquad F(k_5)=E(1)-W_8^1O(1)
$$

$$
F(k_2)=E(2)+W_8^2O(2),\qquad F(k_6)=E(2)-W_8^2O(2)
$$

$$
F(k_3)=E(3)+W_8^3O(3),\qquad F(k_7)=E(3)-W_8^3O(3)
$$

So once we know $E(0)$ through $E(3)$ and $O(0)$ through $O(3)$, we can find all eight values of $F(k_m)$.

Let’s count the multiplications so far. Each of the two sums takes four multiplications, and we evaluate both sums for four values of $m$. Add four twiddle factor multiplications and we get $8\times4+4=36$.

The direct DFT took eight multiplications for each of eight outputs, or 64 in all. We’ve already cut that almost in half!

But the FFT does exactly the same thing again, this time to $E(m)$ and $O(m)$.

## Eight-point FFT, stage 2

Look closely at the two sums we just defined. Don’t they look exactly like the original DFT?

$$
E\left(m\right)=\sum _{n'=0}^3f(x_{2n'})\, e^{-i\frac{2mn'}{4}\pi }
$$

$$
O\left(m\right)=\sum _{n'=0}^3f(x_{2n'+1})\, e^{-i\frac{2mn'}{4}\pi }
$$

We can split each one into even and odd terms again and pull out a twiddle factor. Let’s call the even and odd parts of $E(m)$ by the names $EE(m)$ and $EO(m)$, and those of $O(m)$ by the names $OE(m)$ and $OO(m)$.

$$
E(m)=\underbrace{\sum _{n''=0}^1f(x_{4n''})\, e^{-imn''\pi }}_{EE(m)}+W_8^{2m}\underbrace{\sum _{n''=0}^1f(x_{4n''+2})\, e^{-imn''\pi }}_{EO(m)}
$$

$$
O(m)=\underbrace{\sum _{n''=0}^1f(x_{4n''+1})\, e^{-imn''\pi }}_{OE(m)}+W_8^{2m}\underbrace{\sum _{n''=0}^1f(x_{4n''+3})\, e^{-imn''\pi }}_{OO(m)}
$$

Here’s how periodicity and symmetry show up this time:

$$
EE(m+2)=EE(m),\quad EO(m+2)=EO(m),\quad OE(m+2)=OE(m),\quad OO(m+2)=OO(m)
$$

$$
W_8^{2\left(m+2\right)}=e^{-i\frac{2\left(2m+4\right)}{8}\pi }=e^{-i\frac{4m}{8}\pi }\cdot e^{-i\pi }=-W_8^{2m}
$$

That gives us the following pairs:

$$
E(0)=EE(0)+W_8^0EO(0),\ \ \ E(2)=EE(0)-W_8^0EO(0)
$$

$$
E(1)=EE(1)+W_8^2EO(1),\ \ \ \ E(3)=EE(1)-W_8^2EO(1)
$$

$$
O(0)=OE(0)+W_8^0OO(0),\ \ \ \ O(2)=OE(0)-W_8^0OO(0)
$$

$$
O(1)=OE(1)+W_8^2OO(1),\ \ \ \ O(3)=OE(1)-W_8^2OO(1)
$$

In stage 1, we saw that we could get all eight DFT outputs from the four values each of $E(m)$ and $O(m)$. Now, to get those eight intermediate values, we only need $EE$, $EO$, $OE$, and $OO$ at $m=0$ and $m=1$.

Each time we split a sum, it gets half as long. We’re down to eight sums of two terms each, plus four twiddle factor multiplications. Going back up through stage 1 costs just four more twiddle factor multiplications. That’s $2\times8+4+4=24$ multiplications for the same DFT.

## Eight-point FFT, stage 3

Let’s split $EE$, $EO$, $OE$, and $OO$ one last time. Each sum has only two terms, so splitting it leaves us with individual samples. Writing out the pairs as before, we get:

$$
EE(0)=f(x_0)+W_2^0f(x_4),\ \ \ \ EE(1)=f(x_0)-W_2^0f(x_4)
$$

$$
EO(0)=f(x_2)+W_2^0f(x_6),\ \ \ EO(1)=f(x_2)-W_2^0f(x_6)
$$

$$
OE(0)=f(x_1)+W_2^0f(x_5),\ \ \ OE(1)=f(x_1)-W_2^0f(x_5)
$$

$$
OO(0)=f(x_3)+W_2^0f(x_7),\ \ \ OO(1)=f(x_3)-W_2^0f(x_7)
$$

That means we can start with the eight samples $f(x_0)$ through $f(x_7)$ and work backward from stage 3 to stage 1 to reconstruct the original DFT exactly.

At stage 3, all we have left to count are four twiddle factor multiplications. Stage 2 takes the results from stage 3 and uses another four. Stage 1 takes the results from stage 2 and uses four more. That’s just 12 multiplications in all!

## How many multiplications do we need in general?

Each stage takes $N/2$ multiplications. For this radix-2 FFT, we start with a power of two and keep halving $N$ until we’re down to one sample. That gives us $\log_2 N$ stages. Multiply the two counts together and we get:

$$
\frac{N}{2}\cdot \log _2N
$$

## A few closing thoughts

Honestly, when I started studying the FFT, I was hoping I’d come away with some deep theoretical insight. It turned out to be more about optimizing an algorithm, so I was a little disappointed.

Still, I was pretty impressed that the symmetry and periodicity of complex exponentials alone could bring the multiplication count all the way down from $N^2$ to $(N/2)\log_2 N$. The FFT is one of the most widely used algorithms today. I think it’s worth taking it apart at least once to see for yourself how it works.

This concludes the post. Thank you for taking the time to read it in full.

*This post reflects my own understanding and may contain errors. Questions are always welcome, so please feel free to ask.*
