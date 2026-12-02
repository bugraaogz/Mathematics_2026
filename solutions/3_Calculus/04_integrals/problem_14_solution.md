## Question

For piecewise $f(x)=x+1$ on $[-1,1)$ and $2$ on $[1,3]$, compute $\int_{-1}^3 f(x)\,dx$ and verify geometrically.

## Solution

We split the integral at $x=1$ where the algebraic definition changes:

$$\int_{-1}^3 f(x)\,dx=\int_{-1}^1 (x+1)\,dx+\int_1^3 2\,dx=\left[\frac{x^2}{2}+x\right]_{-1}^1+[2x]_1^3=2+4=6.$$

Geometrically, on $[-1,1]$ the region is a triangle with base $2$ and height $2$, giving area $\frac12(2)(2)=2$. On $[1,3]$ the region is a rectangle with base $2$ and height $2$, giving area $2\times 2=4$. The total geometric area is $2+4=6$, matching the analytical integral.
