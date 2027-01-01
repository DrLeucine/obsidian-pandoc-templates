---
title: "The Butterfly in Three Equations"
abstract: Three short equations are enough for weather that nobody can predict.
  We write down the Lorenz system, draw its attractor, and list the values that
  make it chaotic. The note behind this paper is plain Markdown.
keywords: [chaos, attractor, weather]
authors:
  - name: Your Name
    affiliation: Department of Mathematics
    institution: Your University
    email: you@example.com
    address: Your City
  - name: A. Coauthor
    affiliation: Department of Physics
    institution: Another University
    email: coauthor@example.com
    address: Another City
bibliography: lorenz.bib
reference-section-title: References
text1: One note, fourteen papers
titlepage-logo: lorenz.pdf
logo-width: 75mm
---

# Introduction

In 1963, Edward Lorenz reduced a model of moving air to three variables [@lorenz1963]. The result was small enough for one line of paper, and still never repeated itself. Two starts that differ by a hair soon have nothing in common. This is the **butterfly effect**.

![The Lorenz attractor for $\sigma = 10$, $\rho = 28$ and $\beta = 8/3$, seen from the side. The colour shows time.](lorenz.pdf){width=85%}

# The system

The state $(x, y, z)$ follows

$$
\begin{aligned}
\dot{x} &= \sigma (y - x), \\
\dot{y} &= x (\rho - z) - y, \\
\dot{z} &= x y - \beta z.
\end{aligned}
$$

# The values

| Symbol | Meaning | Value |
|:--|:--|--:|
| $\sigma$ | Prandtl number | $10$ |
| $\rho$ | Rayleigh number, scaled | $28$ |
| $\beta$ | Shape of the cell | $8/3$ |

: The values that Lorenz used.

For small $\rho$, the air comes to rest or turns at a constant speed. Above $\rho \approx 24.74$, both steady flows are unstable, and the path jumps between the two wings without a pattern.

# Two starts, two futures

On average, a small distance $d_0$ between two starts grows as $d(t) \approx d_0 e^{\lambda t}$, with $\lambda \approx 0.9$. Better instruments help less than one would hope: a start that is a *thousand* times more exact gives only about eight more units of time.

| First distance | Time until the paths part |
|:--|--:|
| $10^{-3}$ | $7.7$ |
| $10^{-6}$ | $15.4$ |
| $10^{-9}$ | $23.0$ |

: Time until the distance is 1, from the formula above.

# What to remember

A rule can be exact and its future still unknown. The path never leaves the attractor, so the *kind* of weather is predictable, but the day is not.
