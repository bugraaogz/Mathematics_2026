## Question

From a $30\,\mathrm{cm}\times40\,\mathrm{cm}$ sheet, squares of side length $x$ are cut from the corners and the edges are folded up to form an open box.

Write the volume as a function of $x$, determine the physically meaningful domain, and find the value of $x$ for which the volume is greatest.

## Solution

1. Volume function $V(x)$:
The base dimensions are $(30 - 2x)$ and $(40 - 2x)$, with height $x$.
$$V(x) = x(30-2x)(40-2x) = 4x^3 - 140x^2 + 1200x$$

2. Physically meaningful domain:
All dimensions must be positive ($x > 0$, $30-2x > 0$, $40-2x > 0$), yielding $D_V = (0, 15)$.

3. Optimization:
$$V'(x) = 12x^2 - 280x + 1200 = 4(3x^2 - 70x + 300) = 0$$
Using the quadratic formula for $3x^2 - 70x + 300 = 0$:
$$x = \frac{70 \pm \sqrt{4900 - 3600}}{6} = \frac{70 \pm 10\sqrt{13}}{6} = \frac{35 \pm 5\sqrt{13}}{3}$$
Evaluating roots: $x_1 = \frac{35 + 5\sqrt{13}}{3} \approx 17.68$ (outside domain) and $x_2 = \frac{35 - 5\sqrt{13}}{3} \approx 5.66\,\mathrm{cm} \in (0, 15)$.

Since $V''(5.66) = 24(5.66) - 280 \approx -144.16 < 0$, $x = \frac{35 - 5\sqrt{13}}{3} \approx 5.66\,\mathrm{cm}$ yields the maximum volume.
