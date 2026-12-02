## Question

From the point $P=(0,0,1)$, two lines are drawn with direction vectors

$$v_1=(2,1,-1),\qquad v_2=(2,1,0).$$

For each line, analyze its position relative to the plane $z=0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

1. Plane $\Pi: z=0$ has normal vector $n=(0,0,1)$.

2. Analysis for $L_1$ with direction $v_1 = (2,1,-1)$:
$$v_1 \cdot n = (2,1,-1) \cdot (0,0,1) = -1 \neq 0$$
Since $v_1 \cdot n \neq 0$, line $L_1$ intersects plane $\Pi$ at one point.
Parametric form: $(x,y,z) = (2t, t, 1-t)$. Setting $z=0 \implies 1-t=0 \implies t=1$.
Intersection point $Q = (2,1,0)$.

3. Analysis for $L_2$ with direction $v_2 = (2,1,0)$:
$$v_2 \cdot n = (2,1,0) \cdot (0,0,1) = 0$$
Since $v_2 \cdot n = 0$, line $L_2$ is parallel to plane $\Pi$.

4. Recognizing parallelism without solving:
The $z$-component of direction vector $v_2$ is $0$, meaning movement along $L_2$ causes zero change in the $z$-coordinate ($z$ remains constant at $1$). A line with constant $z=1$ can never intersect the plane $z=0$.
