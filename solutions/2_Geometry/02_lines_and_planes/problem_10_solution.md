## Question

Find the orthogonal projection of $P=(2,1,3)$ onto the plane $x+y+z=3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Solution

1. Normal vector $n = (1,1,1)$. Line through $P(2,1,3)$ in direction $n$:
$$L(t) = (2+t, 1+t, 3+t)$$

2. Intersect $L(t)$ with $x+y+z=3$:
$$(2+t) + (1+t) + (3+t) = 3 \implies 6 + 3t = 3 \implies t = -1$$
Orthogonal projection $P_0$:
$$P_0 = (2-1, 1-1, 3-1) = (1,0,2)$$

3. Reflection $P'$ across plane ($t = 2(-1) = -2$):
$$P' = (2-2, 1-2, 3-2) = (0,-1,1)$$

4. Verification:
Midpoint $M = \frac{P + P'}{2} = \frac{(2,1,3) + (0,-1,1)}{2} = (1,0,2) = P_0$.
Substituting $M(1,0,2)$ into $x+y+z=3 \implies 1 + 0 + 2 = 3$ (Satisfied).
