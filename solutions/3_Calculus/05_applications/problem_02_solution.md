## Question

A rectangle has perimeter $40$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

## Solution

1. Area function:
Let $x$ be the length of one side. The adjacent side is $y = \frac{40 - 2x}{2} = 20 - x$.
$$A(x) = x(20-x) = 20x - x^2$$

2. Geometric domain:
Both side lengths must be strictly positive: $x > 0$ and $20 - x > 0 \implies D_A = (0, 20)$.

3. Critical point and dimensions:
$$A'(x) = 20 - 2x = 0 \implies x = 10$$
Corresponding side length $y = 20 - 10 = 10$. The dimensions giving maximum area are $10 \times 10$ (a square).

4. Justification:
The second derivative is $A''(x) = -2 < 0$ for all $x \in D_A$, which confirms that $x = 10$ provides a unique strict global maximum area of $A(10) = 100$.
