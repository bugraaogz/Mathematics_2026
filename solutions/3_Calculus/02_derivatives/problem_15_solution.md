## Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$\frac{f(x_0+h)-f(x_0)}h$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

1. Selected function and point:
   - Function: $f(x) = x^2 - 3x + 1$ (from Problem 10) at $x_0 = 2$.
   - Exact derivative: $f'(x) = 2x - 3 \implies f'(2) = 1$.
   - Value at point: $f(2) = -1$.

2. Difference quotient computations $\frac{f(2+h) - f(2)}{h} = \frac{f(2+h) + 1}{h}$:
   - **For $h = 1$:** $f(3) = 1 \implies \frac{1 - (-1)}{1} = 2.0$
   - **For $h = 0.1$:** $f(2.1) = -0.89 \implies \frac{-0.89 - (-1)}{0.1} = \frac{0.11}{0.1} = 1.1$
   - **For $h = 0.01$:** $f(2.01) = -0.9899 \implies \frac{-0.9899 - (-1)}{0.01} = \frac{0.0101}{0.01} = 1.01$

3. Comparison and explanation:
   - As $h$ decreases ($1 \to 0.1 \to 0.01$), the difference quotient values ($2.0 \to 1.1 \to 1.01$) converge toward $1.0$, which matches the exact analytical derivative $f'(2) = 1$.
   - **Why computations do not replace a limit:** Evaluating a few values provides empirical evidence of a trend, but only a formal limit argument guarantees that the quotient converges continuously for *every* possible sequence of $h \to 0$ without unexpected behavior.
