## Question

For

$$f(x)=\frac{x^2+1}{x-1}$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

## Solution

1. Domain of $f(x)$:
The denominator cannot be zero ($x - 1 \neq 0$), so $D_f = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, \infty)$.

2. Quotient Rule $\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}$:
   Let $u = x^2+1 \implies u' = 2x$ and $v = x-1 \implies v' = 1$.
$$f'(x) = \frac{2x(x-1) - (x^2+1)(1)}{(x-1)^2} = \frac{2x^2 - 2x - x^2 - 1}{(x-1)^2} = \frac{x^2 - 2x - 1}{(x-1)^2}$$

3. Importance of restriction $x \neq 1$:
At $x=1$, the original function has a vertical asymptote (point of discontinuity). Because the function is not defined at $x=1$, it cannot have a derivative or a tangent line at that point. Thus, $x \neq 1$ must be excluded from $D_{f'}$.
