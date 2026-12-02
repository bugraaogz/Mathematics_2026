## Question

For

$$f_a(x)=x^3-3ax$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

## Solution

First derivative:
$$f_a'(x) = 3x^2 - 3a = 3(x^2 - a)$$

1. **Case $a > 0$:**
   - Critical points: $x^2 = a \implies x = \pm\sqrt{a}$ (2 distinct critical points).
   - $f_a''(x) = 6x \implies f_a''(-\sqrt{a}) = -6\sqrt{a} < 0$ (**Local Maximum**), $f_a''(\sqrt{a}) = 6\sqrt{a} > 0$ (**Local Minimum**).
   - The graph has two local extrema and standard cubic non-monotonic shape.

2. **Case $a = 0$:**
   - Critical points: $f_0'(x) = 3x^2 = 0 \implies x = 0$ (1 critical point).
   - $f_0'(x) \ge 0$ for all $x$, so $f$ is strictly increasing on $\mathbb{R}$. The origin $(0,0)$ is a horizontal inflection point, not a local extremum.

3. **Case $a < 0$:**
   - Critical points: $x^2 = a$ has no real solutions ($f_a'(x) = 3x^2 + 3|a| > 0$ for all $x$).
   - 0 critical points. $f_a(x)$ is strictly increasing on $\mathbb{R}$ with no extrema.
