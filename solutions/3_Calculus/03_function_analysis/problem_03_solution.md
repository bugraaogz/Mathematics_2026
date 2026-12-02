## Question

Analyze the domain, zeros, asymptotes, and monotonicity of

$$f(x)=\frac{x+1}{x-2}.$$

Finally, sketch a graph consistent with all the information obtained.

## Solution

1. Domain:
Denominator cannot be zero: $x - 2 \neq 0 \implies D_f = \mathbb{R} \setminus \{2\} = (-\infty, 2) \cup (2, \infty)$.

2. Zeros and intercepts:
   - $x$-intercept: $x + 1 = 0 \implies x = -1$. Point: $(-1, 0)$.
   - $y$-intercept: $f(0) = \frac{0+1}{0-2} = -\frac{1}{2}$. Point: $\left(0, -\frac{1}{2}\right)$.

3. Asymptotes:
   - **Vertical Asymptote at $x = 2$:**
     $$\lim_{x\to 2^-} \frac{x+1}{x-2} = -\infty,\qquad \lim_{x\to 2^+} \frac{x+1}{x-2} = +\infty$$
   - **Horizontal Asymptote at $y = 1$:**
     $$\lim_{x\to \pm\infty} \frac{x+1}{x-2} = \lim_{x\to \pm\infty} \frac{1 + \frac{1}{x}}{1 - \frac{2}{x}} = 1$$

4. Monotonicity via Quotient Rule:
$$f'(x) = \frac{1(x-2) - (x+1)(1)}{(x-2)^2} = \frac{x - 2 - x - 1}{(x-2)^2} = \frac{-3}{(x-2)^2}$$
Since $f'(x) < 0$ for all $x \in D_f$, the function is strictly decreasing on $(-\infty, 2)$ and on $(2, \infty)$. It has no local extrema.
