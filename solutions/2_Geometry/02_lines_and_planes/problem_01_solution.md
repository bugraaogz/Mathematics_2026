## Question

Find the equation of the line through $A=(1,2)$ and $B=(4,-1)$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Solution

1. Direction vector $v$:
$$v = B - A = (4-1, -1-2) = (3,-3) \quad \text{or simplified} \quad v = (1,-1)$$

2. Parametric form:
$$(x,y) = (1,2) + t(1,-1), \quad t \in \mathbb{R}$$
$$\begin{cases} x = 1 + t \\ y = 2 - t \end{cases}$$

3. General form:
Slope $m = \frac{-1-2}{4-1} = -1 \implies y - 2 = -1(x - 1) \implies x + y - 3 = 0$.
Normal vector $n = (1,1)$.
Check orthogonality: $n \cdot v = (1,1) \cdot (1,-1) = 1 - 1 = 0$.

4. Verification of points $A$ and $B$:
- Point $A(1,2)$: $1 + 2 - 3 = 0$ (Satisfied)
- Point $B(4,-1)$: $4 + (-1) - 3 = 0$ (Satisfied)
