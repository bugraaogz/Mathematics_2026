## Question

Using only

$$f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Solution

1. Difference quotient setup:
$$\frac{f(x+h) - f(x)}{h} = \frac{(x+h)^2 - x^2}{h} = \frac{x^2 + 2xh + h^2 - x^2}{h} = \frac{2xh + h^2}{h}$$

2. Simplify algebraic fraction for $h \neq 0$:
$$\frac{h(2x + h)}{h} = 2x + h$$

3. Limit step:
$$f'(x) = \lim_{h\to0} (2x + h) = 2x + 0 = 2x$$

4. Comparison and limit usage:
   - **Power rule comparison:** The power rule gives $\frac{d}{dx}(x^2) = 2x^{2-1} = 2x$, matching the result exactly.
   - **Limit usage:** The limit is used in the final step to evaluate the behavior as $h \to 0$, eliminating the remaining $h$ term after canceling $h$ from the denominator.
