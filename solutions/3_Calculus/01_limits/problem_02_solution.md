## Question

Compute

$$\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

1. First limit calculation:
$$\lim_{n\to\infty}\frac{3n+1}{n^2+4} = \lim_{n\to\infty}\frac{\frac{3}{n} + \frac{1}{n^2}}{1 + \frac{4}{n^2}} = \frac{0 + 0}{1 + 0} = 0$$

2. Second limit calculation:
$$\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = \lim_{n\to\infty}\frac{2n - \frac{1}{n}}{5 + \frac{1}{n^2}} = \frac{\infty - 0}{5 + 0} = \infty$$

3. General observation:
For a sequence given by a quotient of polynomials $\lim_{n\to\infty} \frac{P(n)}{Q(n)}$:
- If $\deg(P) < \deg(Q)$, the denominator grows faster, so the limit is always $0$.
- If $\deg(P) > \deg(Q)$, the numerator grows faster, so the limit diverges to $\infty$ (or $-\infty$).
- If $\deg(P) = \deg(Q)$, the limit is finite and equals the ratio of the leading coefficients.
