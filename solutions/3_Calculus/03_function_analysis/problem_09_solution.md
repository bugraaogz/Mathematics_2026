## Question

Analyze the asymptotes of

$$f(x)=\frac{x^2+1}{x-1}.$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

## Solution

1. Vertical Asymptote:
Denominator vanishes at $x = 1$.
$$\lim_{x\to 1^-} \frac{x^2+1}{x-1} = -\infty,\qquad \lim_{x\to 1^+} \frac{x^2+1}{x-1} = +\infty$$
Thus, $x = 1$ is a **vertical asymptote**.

2. Polynomial division:
Dividing $x^2 + 1$ by $x - 1$:
$$f(x) = x + 1 + \frac{2}{x-1}$$

3. Oblique Asymptote:
As $|x| \to \infty$, the remainder term vanishes:
$$\lim_{|x|\to\infty} \frac{2}{x-1} = 0 \implies \lim_{|x|\to\infty} [f(x) - (x + 1)] = 0$$
Therefore, the line $y = x + 1$ is an **oblique asymptote** as $x \to +\infty$ and $x \to -\infty$.
