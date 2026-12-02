## Question

Compute

$$\lim_{x\to0}(1+3x)^{1/x}.$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

1. Substitute variable $y = 3x$. As $x \to 0$, $y \to 0$, and $\frac{1}{x} = \frac{3}{y}$:
$$\lim_{x\to0}(1+3x)^{1/x} = \lim_{y\to0}(1+y)^{3/y} = \lim_{y\to0}\left[(1+y)^{1/y}\right]^3$$

2. Apply the fundamental exponential limit $\lim_{y\to0}(1+y)^{1/y} = e$ (which is equivalent to $\lim_{n\to\infty}(1+1/n)^n = e$ from Exercise 5 under $y = 1/n$):
$$\left[\lim_{y\to0}(1+y)^{1/y}\right]^3 = e^3$$
