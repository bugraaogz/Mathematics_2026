## Question

Consider the two equations:

$$4x^2+9y^2-8x+36y+4=0,$$

$$4x^2+y^2=z^2.$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

1. First Equation: $4x^2+9y^2-8x+36y+4=0$
   - Complete squares:
     $$4(x^2 - 2x + 1) - 4 + 9(y^2 + 4y + 4) - 36 + 4 = 0$$
     $$4(x-1)^2 + 9(y+2)^2 = 36 \implies \frac{(x-1)^2}{9} + \frac{(y+2)^2}{4} = 1$$
   - **Type:** Shifted Ellipse centered at $C(1, -2)$.
   - **Features:** Semi-major axis $a = 3$ (horizontal), semi-minor axis $b = 2$ (vertical).

2. Second Equation: $4x^2+y^2=z^2$
   - **Cross-sections $z=c$:**
     For $c \neq 0$, $\frac{x^2}{(c/2)^2} + \frac{y^2}{c^2} = 1$, which are ellipses with horizontal semi-axis $|c|/2$ and vertical semi-axis $|c|$. At $z=0$, single point $(0,0,0)$.
   - **Cross-section $x=0$:** $y^2 = z^2 \implies z = \pm y$ (Pair of intersecting lines with slope $\pm 1$).
   - **Cross-section $y=0$:** $4x^2 = z^2 \implies z = \pm 2x$ (Pair of intersecting lines with steeper slope $\pm 2$).
   - **Surface Identification:** **Elliptic Cone** with elliptical cross-sections stretched twice as much along the $y$-axis compared to the $x$-axis.
