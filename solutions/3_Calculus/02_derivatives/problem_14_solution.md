## Question

Investigate the behavior at $x=0$ of

$$f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0.
\end{cases}$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Solution

1. Continuity at $x=0$:
   - $\lim_{x\to0^-} f(x) = \lim_{x\to0^-} (ax) = 0$
   - $\lim_{x\to0^+} f(x) = \lim_{x\to0^+} (x^2) = 0$
   - $f(0) = 0$
   The function is continuous at $x=0$ for **all values of $a \in \mathbb{R}$**.

2. One-sided derivatives at $x=0$:
   - Left-hand derivative: $f'_-(0) = \lim_{h\to0^-} \frac{a(0+h) - 0}{h} = a$
   - Right-hand derivative: $f'_+(0) = \lim_{h\to0^+} \frac{(0+h)^2 - 0}{h} = \lim_{h\to0^+} h = 0$
   Both one-sided derivatives exist for all $a$, but they agree ($f'_-(0) = f'_+(0)$) if and only if $a = 0$.

3. Differentiability:
   $f(x)$ is differentiable at $x=0$ if and only if **$a = 0$**.

4. Continuity vs. Differentiability explanation:
Continuity guarantees that the graph has no gaps or jumps at $x=0$. However, differentiability additionally requires the slope of the curve to transition smoothly without a sharp corner (kink). For $a \neq 0$, a sharp corner exists at the origin.
