## Question

For

$$f(x)=(3x^2-2x+1)^5$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Solution

1. Identification of functions:
   - Outer function: $g(u) = u^5 \implies g'(u) = 5u^4$
   - Inner function: $u(x) = 3x^2 - 2x + 1 \implies u'(x) = 6x - 2$

2. Application of the Chain Rule $f'(x) = g'(u(x)) \cdot u'(x)$:
$$f'(x) = 5(3x^2 - 2x + 1)^4 \cdot (6x - 2) = 10(3x - 1)(3x^2 - 2x + 1)^4$$

3. Origin of the additional factor:
The factor $(6x-2)$ is the derivative of the inner expression $u(x)$. Under the chain rule, a change in $x$ first changes the inner expression at a rate of $u'(x)$, which then scales the rate of change of the outer function $g'(u)$.
