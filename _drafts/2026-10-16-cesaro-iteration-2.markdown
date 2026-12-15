---
title: "Cesaro Iteration: Part 2"
author: Catman
layout: post
long: true
---

<div style="display: none; max-height: 0px">

$$\newcommand{\floor}[1]{\left\lfloor{#1}\right\rfloor}
\newcommand{\avg}[1]{\overline{#1}}$$

</div>

## Introduction

In a previous post on [Cesaro Means](2025-07-30-cesaro-iteration.markdown),
I conjectured that the $\liminf$ and $\limsup$ of the sequence

$$0,1,1,0,0,0,0,1,1,1,1,1,1,1,1,1,\dots$$

close in on $1/2$ upon applying Cesaro means repeatedly. In this post, I will showcase a result which solves this and many more problems.

## A Continuous Analog

Let $f:[1,r)\to\mathbb{R}$ be integrable. We can extend $f$ to the domain $(0,\infty)$ by defining $f(x) = f(x / r^{\floor{\log_r(x)}})$. This creates multiple copies of $f$ scaled horizontally by factors of $r$, as shown here:

<img src="/assets/images/2026-10-16-graph.png" style="max-width: 100%;">

This is quite similar to the original problem, with the same fractal-like periodic property. We can calculate partial averages via the expected value formula;

$$
\begin{align*}
Cf(x) &= \frac{1}{x}\int_0^x f(t)dt \\
&= \frac{\int_0^1 f(t)dt + \int_1^x f(t)dt}{x}\\
&= \frac{\frac{1}{r-1}\int_1^r f(t)dt + \int_1^x f(t)dt}{x}.  
\end{align*}
$$

The last equality exploits the self-similarity of $f$ so that all inputs are in $[1,r)$ as long as $x$ is. This should ultimately help, and an explicit formula makes continuous variant of partial averages more well-behaved. Yet another example that integrals can be easier than sums :)

I think it will be nice to shorten this lengthy expression. Since $\frac{1}{r-1}\int_1^r f(t)dt$ doesn't depend on $x$, it is constant; I'll call it $\avg{f}$, because it's the average of $f$ over the interval $[1,r)$. So we have

$$Cf(x) = \frac{1}{x}\left(\avg{f} + \int_1^x f(t)dt\right)$$

### Properties of $C$

Let's look at some facts about $C$ which will be helpful.
#### The Pulling Property

If $f$ is continuous, then $Cf(x)$ is differentiable; we have

$$\frac{d}{dx}Cf(x) = \frac{f(x) - Cf(x)}{x^2}.$$

intuitively, $Cf(x)$ increases if $f(x)$ is higher, and decreases if $f(x)$ is lower. This makes a lot of sense for an average. To make this more clear, I like to think about GPA: If you score higher than your current GPA, the GPA will increase.

#### Shrinkage
The range of $Cf$ is small enough compared to $f$ that the diameter approaches $0$ when applying $C$ repeatedly.

Suppose $f$ is continuous on the interval $[1, r]$. Then by IVT and EVT, the image of $f$ is some closed interval $[a, b]$, and $\avg{f}$ is somewhere in this interval (integrate the inequality $a \le f \le b$).

Then for any $x\in [1, r]$, we have

$$
\begin{align*}
Cf(x) &= \frac{1}{x}\left(\avg{f} + \int_1^x f(t)dt\right) \\
&\le \frac{1}{x}\avg{f} + \frac{1}{x}\int_1^x b\, dt \\
&= \frac{1}{x}\avg{f} + \frac{x-1}{x}b \\
&\le \frac{1}{r}\avg{f} + \frac{r-1}{r}b.
\end{align*}
$$

This is a weighted average of $\avg{f}$ and the upper bound $b$. Similarly, we can bound $Cf$ below by $\frac{1}{r}\avg{f} + \frac{r-1}{r}a$. Subtracting these bounds, the diameter of $Cf$ is at most

$$\frac{r-1}{r}(b-a).$$

The diameter decreases at least by a factor of $\frac{r-1}{r}$ for each application of $C$, so repeatedly applying $C$ causes the diameter to converge to $0$, and the function to approach some constant.

### The Average

