## Question

Analyze the position of

$$L_1:(x,y,z)=(1,1,0)+t(1,2,1),$$

$$L_2:(x,y,z)=(2,0,1)+s(0,1,-1).$$

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

## Solution

1. Direction vectors: $v_1 = (1,2,1)$ and $v_2 = (0,1,-1)$.
Since $v_1$ is not a scalar multiple of $v_2$, the lines are **not parallel**.

2. Test for intersection by setting $L_1(t) = L_2(s)$:
- $x$-coordinate: $1 + t = 2 \implies t = 1$
- $y$-coordinate: $1 + 2t = s \implies 1 + 2(1) = 3 \implies s = 3$
- $z$-coordinate: $0 + t = 1 - s \implies 1 = 1 - 3 \implies 1 = -2$ (Contradiction!)

3. Classification:
Because the direction vectors are non-parallel and the system of equations has no solution, lines $L_1$ and $L_2$ are **skew lines**.
