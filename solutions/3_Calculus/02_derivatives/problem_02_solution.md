## Question

For

$$f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

## Solution

1. Rewrite function using rational powers:
$$f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}$$

2. Domain of $f(x)$:
   - The term $x^{1/2} = \sqrt{x}$ requires $x \ge 0$.
   - The term $x^{-2} = \frac{1}{x^2}$ requires $x \neq 0$.
   - Combining these restrictions yields $D_f = (0, \infty)$.

3. Derivative using power rule:
$$f'(x) = 2\left(\frac{1}{2}x^{-1/2}\right) - 3(-2x^{-3}) + \frac{3}{2}x^{1/2} = x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2}$$
$$f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}$$

4. Domain comparison:
The domain of the derivative is $D_{f'} = (0, \infty)$, which is identical to the domain of the original function $D_f$.
