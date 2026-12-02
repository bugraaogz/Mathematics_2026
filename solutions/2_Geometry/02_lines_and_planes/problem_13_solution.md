## Question

Find the point on the plane $x+2y+2z=4$ closest to $P=(3,0,0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

1. Normal vector $n = (1,2,2)$. Line through $P(3,0,0)$ along $n$:
$$L(t) = (3+t, 2t, 2t)$$

2. Intersect $L(t)$ with $x+2y+2z=4$:
$$(3+t) + 2(2t) + 2(2t) = 4 \implies 3 + 9t = 4 \implies t = \frac{1}{9}$$
Closest point $Q$:
$$Q = \left(3+\frac{1}{9},\, \frac{2}{9},\, \frac{2}{9}\right) = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$$

3. Distance $d(P,Q)$:
$$d(P,Q) = \frac{|1(3) + 2(0) + 2(0) - 4|}{\sqrt{1^2+2^2+2^2}} = \frac{|-1|}{\sqrt{9}} = \frac{1}{3}$$

4. Perpendicularity check:
$$\overrightarrow{PQ} = Q - P = \left(\frac{1}{9}, \frac{2}{9}, \frac{2}{9}\right) = \frac{1}{9}(1,2,2) = \frac{1}{9}n$$
Since $\overrightarrow{PQ}$ is a scalar multiple of normal $n$, the segment $PQ$ is perpendicular to the plane.
