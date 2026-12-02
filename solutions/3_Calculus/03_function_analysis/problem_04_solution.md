## Question

Analyze

$$f(x)=\frac1{x^2-1}.$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

## Solution

1. Domain:
$x^2 - 1 \neq 0 \implies x \neq \pm 1$. Thus, $D_f = (-\infty, -1) \cup (-1, 1) \cup (1, \infty)$.

2. Asymptotes:
   - **Vertical Asymptotes:** $x = -1$ and $x = 1$.
   - **Horizontal Asymptote:** $y = 0$ since $\lim_{x\to \pm\infty} \frac{1}{x^2-1} = 0$.

3. Sign of $f(x)$:
   - On $(-\infty, -1)$: $x^2 - 1 > 0 \implies f(x) > 0$.
   - On $(-1, 1)$: $x^2 - 1 < 0 \implies f(x) < 0$.
   - On $(1, \infty)$: $x^2 - 1 > 0 \implies f(x) > 0$.

4. Monotonicity:
$$f'(x) = \frac{-2x}{(x^2-1)^2}$$
   - On $(-\infty, -1)$: $f'(x) > 0 \implies$ strictly increasing.
   - On $(-1, 0)$: $f'(x) > 0 \implies$ strictly increasing.
   - On $(0, 1)$: $f'(x) < 0 \implies$ strictly decreasing.
   - On $(1, \infty)$: $f'(x) < 0 \implies$ strictly decreasing.
   - Local Maximum at $x = 0$, with value $f(0) = -1$.

5. Separate interval analysis explanation:
The domain consists of three disjoint open intervals separated by infinite discontinuities at $x = -1$ and $x = 1$. Monotonicity and signs cannot be connected across domain gaps.
