## Question

Find a parametric equation of the line that is the intersection of

$$x+y+z=3,\qquad x-y+z=1.$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

1. Method 1: System of equations
Adding equations: $2x + 2z = 4 \implies x + z = 2 \implies x = 2 - z$.
Subtracting equations: $2y = 2 \implies y = 1$.
Setting parameter $z = t$:
$$(x,y,z) = (2,1,0) + t(-1,0,1) \implies v^{(1)} = (-1,0,1)$$

2. Method 2: Cross product of plane normals ($n_1=(1,1,1), n_2=(1,-1,1)$)
$$v^{(2)} = n_1 \times n_2 = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 1 & 1 \\ 1 & -1 & 1 \end{vmatrix} = (1-(-1))\mathbf{i} - (1-1)\mathbf{j} + (-1-1)\mathbf{k} = (2,0,-2)$$

3. Comparison:
$$v^{(2)} = (2,0,-2) = -2(-1,0,1) = -2 v^{(1)}$$
Both direction vectors are parallel scalar multiples, generating the exact same line in space.
