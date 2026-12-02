## Question

Compute

$$\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

1. Multiply and divide by the conjugate expression $(\sqrt{n^2+5n} + n)$:
$$\lim_{n\to\infty} \frac{(\sqrt{n^2+5n}-n)(\sqrt{n^2+5n}+n)}{\sqrt{n^2+5n}+n} = \lim_{n\to\infty} \frac{(n^2+5n) - n^2}{\sqrt{n^2+5n}+n} = \lim_{n\to\infty} \frac{5n}{\sqrt{n^2+5n}+n}$$

2. Divide numerator and denominator by $n$:
$$\lim_{n\to\infty} \frac{5}{\sqrt{1 + \frac{5}{n}} + 1} = \frac{5}{\sqrt{1+0} + 1} = \frac{5}{2}$$

3. Explanation:
The original expression presents an indeterminate form of type $\infty - \infty$. Multiplying by the conjugate uses the identity $(a-b)(a+b) = a^2 - b^2$ to eliminate the square root in the numerator. This converts the subtraction of two large quantities into a rational fraction where terms in the denominator reinforce each other ($\infty + \infty$), allowing straightforward evaluation by dominant terms.
