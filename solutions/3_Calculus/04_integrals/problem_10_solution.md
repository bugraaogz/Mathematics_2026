## Question

Estimate $\int_0^2(x^2+1)\,dx$ using $1\le x^2+1\le 5$, compute it exactly, compare with the estimate, and explain what error this check detects.

## Solution

On $[0,2]$ with interval width $\Delta x=2$, the bounds $1\le x^2+1\le 5$ imply $1\cdot 2\le\int_0^2(x^2+1)\,dx\le 5\cdot 2$, so the value must lie in $[2,10]$.

Computing the exact value gives

$$\int_0^2(x^2+1)\,dx=\left[\frac{x^3}{3}+x\right]_0^2=\frac{8}{3}+2=\frac{14}{3}.$$

Since $\frac{14}{3}\approx 4.67$, the exact value lies comfortably within $[2,10]$. This check detects gross computational errors such as incorrect algebraic signs, swapped integration limits, or wrong antiderivative powers.
