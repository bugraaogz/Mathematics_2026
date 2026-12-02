## Question

For

$$f(x)=\sin(x^2+1)$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Solution

1. Identification of components:
   - Outer function: $g(u) = \sin u \implies g'(u) = \cos u$
   - Inner function: $u(x) = x^2 + 1 \implies u'(x) = 2x$

2. Derivative using Chain Rule:
$$f'(x) = \cos(x^2+1) \cdot 2x = 2x\cos(x^2+1)$$

3. Evaluation and sign at $x=0$:
$$f'(0) = 2(0)\cos(0^2+1) = 0 \cdot \cos(1) = 0$$
The value of $f'(0)$ is zero (neither positive nor negative), indicating a horizontal tangent at $x=0$.
