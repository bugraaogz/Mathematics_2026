## Question

Analyze the monotonicity and extrema of

$$f(x)=xe^{-x}.$$

Also examine the behavior as $x\to\infty$ and explain how the limit affects the shape of the graph on the right-hand side.

## Solution

1. First derivative and critical points:
$$f'(x) = 1 \cdot e^{-x} + x(-e^{-x}) = (1 - x)e^{-x}$$
Since $e^{-x} > 0$ for all $x$, $f'(x) = 0 \implies 1 - x = 0 \implies x = 1$.

2. Monotonicity and extrema:
   - On $(-\infty, 1)$: $f'(x) > 0 \implies f(x)$ is strictly increasing.
   - On $(1, \infty)$: $f'(x) < 0 \implies f(x)$ is strictly decreasing.
   - **Global Maximum:** At $x = 1$, with value $f(1) = 1 \cdot e^{-1} = \frac{1}{e} \approx 0.368$.

3. End behavior as $x \to \infty$:
$$\lim_{x\to\infty} xe^{-x} = \lim_{x\to\infty} \frac{x}{e^x} = 0 \quad (\text{via L'Hôpital's Rule})$$

4. Effect on graph shape:
After reaching its maximum at $\left(1, \frac{1}{e}\right)$, the graph decreases smoothly towards the $x$-axis, approaching the horizontal asymptote $y = 0$ from above as $x \to \infty$.
