## Question

For

$$f(x)=x^4-4x^2$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

## Solution

1. First derivative and extrema:
$$f'(x) = 4x^3 - 8x = 4x(x^2 - 2) = 0 \implies x = 0, \quad x = \pm\sqrt{2}$$
   - **Local Minima:** At $x = \pm\sqrt{2}$, with value $f(\pm\sqrt{2}) = (\sqrt{2})^4 - 4(\sqrt{2})^2 = 4 - 8 = -4$. Points: $(\pm\sqrt{2}, -4)$.
   - **Local Maximum:** At $x = 0$, with value $f(0) = 0$. Point: $(0,0)$.

2. Second derivative and convexity:
$$f''(x) = 12x^2 - 8 = 4(3x^2 - 2) = 0 \implies x = \pm\sqrt{\frac{2}{3}} = \pm\frac{\sqrt{6}}{3}$$
   - On $\left(-\infty, -\sqrt{\frac{2}{3}}\right) \cup \left(\sqrt{\frac{2}{3}}, \infty\right)$: $f''(x) > 0 \implies f(x)$ is **strictly convex** (concave up).
   - On $\left(-\sqrt{\frac{2}{3}}, \sqrt{\frac{2}{3}}\right)$: $f''(x) < 0 \implies f(x)$ is **strictly concave** (concave down).

3. Inflection points:
Evaluating $f$ at $x = \pm\sqrt{\frac{2}{3}}$ yields $f\left(\pm\sqrt{\frac{2}{3}}\right) = \frac{4}{9} - 4\left(\frac{2}{3}\right) = -\frac{20}{9}$.
Inflection points: $\left(-\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$ and $\left(\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$.
