## Question

Find $a$ so that

$$f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2
\end{cases}$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

1. Evaluate individual components at $x=2$:
   - Left-hand limit: $\lim_{x\to2^-} f(x) = \lim_{x\to2^-} (ax+1) = 2a + 1$
   - Right-hand limit: $\lim_{x\to2^+} f(x) = \lim_{x\to2^+} (x^2-1) = 2^2 - 1 = 3$
   - Function value: $f(2) = 2^2 - 1 = 3$

2. Continuity condition:
For $f(x)$ to be continuous at $x=2$, the left-hand limit, right-hand limit, and function value must all be equal:
$$\lim_{x\to2^-} f(x) = \lim_{x\to2^+} f(x) = f(2)$$
$$2a + 1 = 3 \implies 2a = 2 \implies a = 1$$
