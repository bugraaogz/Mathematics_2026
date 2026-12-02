## Question

For

$$L:(x,y,z)=(1,1,0)+t(1,-1,0),\qquad \Pi:x+y+z=2,$$

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

## Solution

1. Direction vector $v = (1,-1,0)$ and plane normal $n = (1,1,1)$.

2. Dot product $v \cdot n$:
$$v \cdot n = 1(1) + (-1)(1) + 0(1) = 0$$
Since $v \cdot n = 0$, direction vector $v$ is orthogonal to normal $n$, meaning line $L$ is parallel to plane $\Pi$.

3. Distinguishing parallel vs. lying in plane:
Substitute point $P_0(1,1,0)$ from $L$ into plane equation $\Pi$:
$$1 + 1 + 0 = 2 \quad \text{(Satisfied)}$$

4. Conclusion:
Since $v \cdot n = 0$ and $P_0 \in \Pi$, line $L$ **lies completely in plane $\Pi$**. The dot product $v \cdot n$ tests orthogonality between direction and normal; $v \cdot n \neq 0$ implies a single intersection point, while $v \cdot n = 0$ indicates parallelism.
