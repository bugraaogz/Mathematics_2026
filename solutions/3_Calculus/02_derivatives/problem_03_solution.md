## Question

For

$$f(x)=(x^2+1)e^x$$

compute the derivative. Then compare the correct result with the incorrect idea

$$f'(x)\stackrel{?}{=}(2x)e^x$$

and explain which term is missing.

## Solution

1. Correct calculation using the Product Rule $(uv)' = u'v + uv'$:
   Let $u = x^2+1 \implies u' = 2x$ and $v = e^x \implies v' = e^x$.
$$f'(x) = (2x)e^x + (x^2+1)e^x = (x^2 + 2x + 1)e^x = (x+1)^2 e^x$$

2. Analysis of the incorrect idea:
   The attempt $f'(x) \stackrel{?}{=} (2x)e^x$ differentiates only the first factor $u(x)$ while leaving $v(x)$ unchanged ($u'v$).

3. Missing term:
   It completely omits the second required term of the product rule, $u(x)v'(x) = (x^2+1)e^x$, which accounts for the rate of change contributed by the exponential factor.
