## Question

For the function

$$f(x)=x^3-3x$$

the derivative was correctly computed as

$$f'(x)=3(x-1)(x+1).$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

## Solution

1. Error in reasoning:
The student incorrectly assumed that a quadratic function with positive leading coefficient is negative outside its zeros. For $f'(x) = 3(x^2-1)$, the parabola opens upwards ($a = 3 > 0$), which means it is **positive outside its roots** and **negative between them**.

2. Correct sign chart for $f'(x) = 3(x-1)(x+1)$:
   - On $(-\infty, -1)$: $f'(x) > 0$
   - On $(-1, 1)$: $f'(x) < 0$
   - On $(1, \infty)$: $f'(x) > 0$

3. Correct monotonicity and extrema:
   - Strictly **increasing** on $(-\infty, -1)$ and $(1, \infty)$.
   - Strictly **decreasing** on $(-1, 1)$.
   - **Local Maximum at $x = -1$** with value $f(-1) = 2$.
   - **Local Minimum at $x = 1$** with value $f(1) = -2$.

4. Test points verification:
   - Interval $(-\infty, -1)$: Test $x = -2 \implies f'(-2) = 3(-3)(-1) = 9 > 0$ (Increasing).
   - Interval $(-1, 1)$: Test $x = 0 \implies f'(0) = 3(-1)(1) = -3 < 0$ (Decreasing).
   - Interval $(1, \infty)$: Test $x = 2 \implies f'(2) = 3(1)(3) = 9 > 0$ (Increasing).
