## Question

The region under the graph

$$y=\sqrt{x},\qquad x\in[0,4],$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

## Solution

1. Disk method volume integral:
$$V = \pi \int_0^4 y^2\,dx = \pi \int_0^4 (\sqrt{x})^2\,dx = \pi \int_0^4 x\,dx$$

2. Computation:
$$V = \pi \left[\frac{x^2}{2}\right]_0^4 = \pi \left(\frac{16}{2} - 0\right) = 8\pi$$

3. Origin of factor $\pi y^2$:
Rotating a vertical segment of height $y = f(x)$ around the $x$-axis generates a circular cross-sectional disk of radius $r = y$. The cross-sectional area of this circle is $\pi r^2 = \pi y^2$. Multiplying by disk thickness $dx$ gives infinitesimal volume element $dV = \pi y^2\,dx$, which the integral sums over $[0,4]$.
