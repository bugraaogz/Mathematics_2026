## Question

Analyze the domain, zero, and monotonicity of

$$f(x)=\ln x-x+1.$$

Explain why the analysis must begin with the domain.

## Solution

1. Domain:
The natural logarithm $\ln x$ is defined only for strictly positive real numbers, so $D_f = (0, \infty)$.

2. First derivative and monotonicity:
$$f'(x) = \frac{1}{x} - 1 = \frac{1 - x}{x}$$
   - For $x \in (0, 1)$: $f'(x) > 0 \implies f(x)$ is strictly increasing.
   - For $x \in (1, \infty)$: $f'(x) < 0 \implies f(x)$ is strictly decreasing.
   - **Global Maximum:** At $x = 1$, with value $f(1) = \ln(1) - 1 + 1 = 0$.

3. Zeros of the function:
Since $f(1) = 0$ is the unique global maximum of $f(x)$ on $(0, \infty)$ and $f(x) < 0$ for all $x \neq 1$, $x = 1$ is the **only zero** of $f(x)$.

4. Why analysis must begin with the domain:
Without establishing $D_f = (0, \infty)$, one might incorrectly evaluate $f(x)$ or $f'(x)$ at negative numbers or zero (where $\ln x$ is undefined), leading to false critical points or meaningless conclusions.
