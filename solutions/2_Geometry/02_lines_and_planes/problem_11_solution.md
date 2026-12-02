## Question

Find the equation of the plane containing

$$(x,y,z)=(1,0,2)+t(1,1,-1)$$

and the point $P=(0,2,1)$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

1. Point on line $A=(1,0,2)$, line direction $v=(1,1,-1)$. Point $P=(0,2,1)$.
Vector between points: $u = P - A = (0-1, 2-0, 1-2) = (-1,2,-1)$.

2. Normal vector $n = v \times u$:
$$n = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 1 & -1 \\ -1 & 2 & -1 \end{vmatrix} = (-1-(-2))\mathbf{i} - (-1-1)\mathbf{j} + (2-(-1))\mathbf{k} = (1,2,3)$$

3. Equation of the plane:
$$1(x-1) + 2(y-0) + 3(z-2) = 0 \implies x + 2y + 3z = 7$$

4. Verification:
- Point $P(0,2,1): 0 + 2(2) + 3(1) = 7$ (Satisfied)
- Line points $(1+t, t, 2-t): (1+t) + 2(t) + 3(2-t) = 1 + t + 2t + 6 - 3t = 7$ (Satisfied for all $t$)
