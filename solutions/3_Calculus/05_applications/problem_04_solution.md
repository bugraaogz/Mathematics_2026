## Question

Find the area of the region bounded by the graphs

$$y=x$$

and

$$y=x^2.$$

First find the intersection points and justify which function is greater on the relevant interval.

## Solution

1. Intersection points:
$$x^2 = x \implies x^2 - x = 0 \implies x(x-1) = 0 \implies x = 0 \quad \text{and} \quad x = 1$$
Intersection points are $(0,0)$ and $(1,1)$.

2. Ordering on $[0,1]$:
For $x \in (0,1)$, $x > x^2$ (e.g., at $x=0.5$, $0.5 > 0.25$). Thus, the line $y=x$ lies above the parabola $y=x^2$.

3. Area integration:
$$\text{Area} = \int_0^1 (x - x^2)\,dx = \left[\frac{x^2}{2} - \frac{x^3}{3}\right]_0^1 = \left(\frac{1}{2} - \frac{1}{3}\right) - 0 = \frac{1}{6}$$
