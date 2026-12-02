## Question

Compute

$$\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.$$

Explain why the highest-degree terms determine the result.

## Solution

1. Divide numerator and denominator by the highest power of $n$, which is $n^2$:
$$\lim_{n\to\infty}\frac{\frac{4n^2}{n^2} - \frac{3n}{n^2} + \frac{1}{n^2}}{\frac{2n^2}{n^2} + \frac{5n}{n^2} - \frac{7}{n^2}} = \lim_{n\to\infty}\frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}$$

2. Evaluate the limit as $n \to \infty$ using $\lim_{n\to\infty} \frac{1}{n^k} = 0$ for $k > 0$:
$$\frac{4 - 0 + 0}{2 + 0 - 0} = \frac{4}{2} = 2$$

3. Explanation:
As $n$ grows without bound, lower-degree terms (such as $3n$, $1$, $5n$, and $-7$) become negligibly small compared to $n^2$. Therefore, the overall growth rate of both polynomials is completely dominated by their highest-degree terms ($4n^2$ and $2n^2$), making the limit equal to the ratio of their leading coefficients.
