## Question

Find the equation of the plane through

$$A=(1,0,0),\quad B=(0,1,0),\quad C=(0,0,1).$$

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

## Solution

1. In-plane vectors:
$$\overrightarrow{AB} = B - A = (-1,1,0),\qquad \overrightarrow{AC} = C - A = (-1,0,1)$$

2. Normal vector $n = \overrightarrow{AB} \times \overrightarrow{AC}$:
$$n = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ -1 & 1 & 0 \\ -1 & 0 & 1 \end{vmatrix} = (1-0)\mathbf{i} - (-1-0)\mathbf{j} + (0-(-1))\mathbf{k} = (1,1,1)$$

3. Equation of the plane:
$$1(x-1) + 1(y-0) + 1(z-0) = 0 \implies x + y + z = 1$$

4. Verification on points $A, B, C$:
- Point $A(1,0,0): 1 + 0 + 0 = 1$ (Satisfied)
- Point $B(0,1,0): 0 + 1 + 0 = 1$ (Satisfied)
- Point $C(0,0,1): 0 + 0 + 1 = 1$ (Satisfied)
