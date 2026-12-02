## Question

For

$$f(x)=\ln(x^2+1)$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

## Solution

1. Derivative using Chain Rule $\frac{d}{dx}(\ln u) = \frac{u'}{u}$:
$$f'(x) = \frac{2x}{x^2+1}$$

2. Sign analysis of $f'(x)$ (note $x^2+1 > 0$ for all $x \in \mathbb{R}$):
   - For $x < 0$: $f'(x) < 0$ (negative numerator).
   - For $x = 0$: $f'(0) = 0$.
   - For $x > 0$: $f'(x) > 0$ (positive numerator).

3. Qualitative behavior around zero:
The function $f(x)$ is strictly decreasing on $(-\infty, 0)$, reaches a global minimum at $x=0$ with value $f(0)=\ln(1)=0$, and is strictly increasing on $(0, \infty)$.
