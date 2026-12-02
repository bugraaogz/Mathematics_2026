## Question

For

$$f(x)=(x^2+1)^3e^x$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Solution

1. Calculation Plan:
   - Apply the **Product Rule** to the outer structure $u(x)v(x)$, where $u(x) = (x^2+1)^3$ and $v(x) = e^x$.
   - Apply the **Chain Rule** to factor $u(x) = (x^2+1)^3$ to find $u'(x) = 3(x^2+1)^2 \cdot 2x = 6x(x^2+1)^2$.

2. Derivative calculation:
$$f'(x) = u'(x)v(x) + u(x)v'(x) = 6x(x^2+1)^2 e^x + (x^2+1)^3 e^x$$

3. Factoring common terms $(x^2+1)^2 e^x$:
$$f'(x) = (x^2+1)^2 e^x \left[6x + (x^2+1)\right] = (x^2+1)^2 e^x (x^2 + 6x + 1)$$
