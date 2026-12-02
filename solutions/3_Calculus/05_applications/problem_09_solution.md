## Question

A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

## Solution

1. Volume constraint:
$$V = \pi r^2 h \quad (\text{constant})$$

2. Variable elimination:
$$h = \frac{V}{\pi r^2}$$

3. Surface area function $A(r)$:
$$A(r) = 2\pi r^2 + 2\pi r h = 2\pi r^2 + 2\pi r \left(\frac{V}{\pi r^2}\right) = 2\pi r^2 + \frac{2V}{r}$$

4. Optimization:
$$A'(r) = 4\pi r - \frac{2V}{r^2} = 0 \implies 4\pi r^3 = 2V \implies V = 2\pi r^3$$
Substituting $V = \pi r^2 h$:
$$\pi r^2 h = 2\pi r^3 \implies h = 2r$$
Since $A''(r) = 4\pi + \frac{4V}{r^3} > 0$, $h = 2r$ minimizes material usage.

**Geometric interpretation:** Material usage is minimized when the cylinder height $h$ equals its diameter $2r$ (meaning the side profile of the cylinder fits inside a square).
