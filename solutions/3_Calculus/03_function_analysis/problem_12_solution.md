## Question

Analyze

$$f(x)=|x^2-4|.$$

First sketch $x^2-4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

## Solution

1. Inner function $g(x) = x^2 - 4$:
Parabola opening upwards with vertex $(0, -4)$ and zeros at $x = \pm 2$.

2. Piecewise representation of $f(x) = |x^2-4|$:
$$f(x) = \begin{cases} x^2 - 4 & \text{if } x \le -2 \text{ or } x \ge 2, \\ 4 - x^2 & \text{if } -2 < x < 2. \end{cases}$$

3. Effect of absolute value:
The absolute value reflects the negative portion of the graph (the region on $(-2, 2)$ below the $x$-axis) upwards across the $x$-axis, turning the vertex at $(0,-4)$ into a local maximum at $(0,4)$.

4. Points of non-differentiability:
At $x = -2$ and $x = 2$, $f'(x)$ does not exist.
   - Right-hand derivative at $x=2$: $\lim_{x\to 2^+} f'(x) = \lim_{x\to 2^+} (2x) = 4$.
   - Left-hand derivative at $x=2$: $\lim_{x\to 2^-} f'(x) = \lim_{x\to 2^-} (-2x) = -4$.
Geometrically, the reflection creates sharp corners ("kinks") at $(-2,0)$ and $(2,0)$, where the left-hand and right-hand tangent slopes disagree ($4 \neq -4$).
