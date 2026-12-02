## Question

Perform a complete analysis of

$$f(x)=\frac{x}{x^2+1}.$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

## Solution

1. **Domain & Symmetry:** $D_f = \mathbb{R}$. $f(-x) = \frac{-x}{(-x)^2+1} = -f(x)$, so $f$ is an **odd function** (symmetric with respect to the origin).
2. **Zeros:** $f(x) = 0 \iff x = 0$. Intercept: $(0,0)$.
3. **Limits & Asymptotes:** $\lim_{x\to\pm\infty} \frac{x}{x^2+1} = 0$. Horizontal asymptote $y = 0$. No vertical asymptotes.
4. **Monotonicity & Extrema:**
   $$f'(x) = \frac{1(x^2+1) - x(2x)}{(x^2+1)^2} = \frac{1-x^2}{(x^2+1)^2} = 0 \implies x = \pm 1$$
   - Decreasing on $(-\infty, -1)$ and $(1, \infty)$; Increasing on $(-1, 1)$.
   - **Local Minimum:** $\left(-1, -\frac{1}{2}\right)$. **Local Maximum:** $\left(1, \frac{1}{2}\right)$.
5. **Convexity & Inflection Points:**
   $$f''(x) = \frac{-2x(x^2+1)^2 - (1-x^2)\cdot 2(x^2+1)(2x)}{(x^2+1)^4} = \frac{2x(x^2-3)}{(x^2+1)^3} = 0 \implies x = 0, \pm\sqrt{3}$$
   - Concave down on $(-\infty, -\sqrt{3})$ and $(0, \sqrt{3})$; Convex up on $(-\sqrt{3}, 0)$ and $(\sqrt{3}, \infty)$.
   - **Inflection Points:** $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$, $(0,0)$, and $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$.
