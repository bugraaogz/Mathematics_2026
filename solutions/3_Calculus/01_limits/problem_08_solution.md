## Question

Compute

$$\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

1. Rationalize the numerator by multiplying by $(\sqrt{x} + 2)$:
$$\lim_{x\to4}\frac{(\sqrt{x}-2)(\sqrt{x}+2)}{(x-4)(\sqrt{x}+2)} = \lim_{x\to4}\frac{x-4}{(x-4)(\sqrt{x}+2)}$$

2. Cancel the common factor $(x-4)$ for $x \neq 4$:
$$\lim_{x\to4}\frac{1}{\sqrt{x}+2} = \frac{1}{\sqrt{4}+2} = \frac{1}{4}$$

3. Comparison with Exercise 3:
Both exercises use algebraic conjugation based on $(a-b)(a+b) = a^2 - b^2$. In Exercise 3, conjugation resolved an $\infty - \infty$ indeterminate form in a sequence limit; here, it resolves a $0/0$ indeterminate form in a function limit by exposing and canceling the factor $(x-4)$ responsible for the zero in the denominator.
