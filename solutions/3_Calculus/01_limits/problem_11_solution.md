## Question

Compute

$$\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

1. Factor out the dominant exponential term $5^n$:
$$\lim_{n\to\infty}\sqrt[n]{5^n\left(1 + \left(\frac{2}{5}\right)^n\right)} = \lim_{n\to\infty} 5 \cdot \left(1 + \left(\frac{2}{5}\right)^n\right)^{1/n}$$

2. Evaluate the limit:
Since $(2/5)^n \to 0$ as $n \to \infty$, we have $(1+0)^0 = 1$, so:
$$5 \cdot 1 = 5$$

3. Explanation of dominance and transformation:
The term $5^n$ dominates $2^n$ because exponential functions grow according to their base. Unlike polynomial quotients (where we divide all terms by $n^k$), here we factor out the largest base from under an $n$-th root. This isolates a term tending to $1$ inside the root, leaving the base of the dominant term as the limit.
