## Question

Compute

$$\lim_{x\to3}\frac{x^2-4x+3}{x-3}.$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Solution

1. Factor the numerator:
$$x^2 - 4x + 3 = (x-3)(x-1)$$

2. Compute the limit for $x \neq 3$:
$$\lim_{x\to3}\frac{(x-3)(x-1)}{x-3} = \lim_{x\to3}(x-1) = 3 - 1 = 2$$

3. Explanation:
The definition of a limit considers the behavior of $f(x)$ as $x$ gets arbitrarily close to $3$, but explicitly excludes $x = 3$. Because $x \neq 3$ throughout the limiting process, dividing by $(x-3)$ is mathematically valid. The function $f(3)$ is undefined, but its limit as $x \to 3$ exists and equals $2$.
