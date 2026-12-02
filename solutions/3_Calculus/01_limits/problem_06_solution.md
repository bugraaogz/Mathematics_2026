## Question

Compute

$$\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Solution

1. Calculation:
$$\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} = \lim_{x\to\infty}\frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}} = \frac{3 - 0 + 0}{5 + 0 - 0} = \frac{3}{5}$$

2. Comparison with Exercise 1:
   - **What changes:** The variable $x$ varies continuously over real numbers ($x \in \mathbb{R}$), whereas $n$ steps discretely over natural numbers ($n \in \mathbb{N}$).
   - **What stays the same:** The algebraic reduction method (dividing numerator and denominator by the highest power of the variable) is identical. Because $\lim_{x\to\infty} \frac{1}{x^k} = 0$ holds for continuous $x > 0$, the ratio of leading coefficients determines the limit in the exact same manner.
