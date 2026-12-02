## Question

Given

$$\Pi_1:x+y+z=1,\qquad \Pi_2:x-y=2.$$

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

1. Normal vectors:
$$n_1 = (1,1,1),\qquad n_2 = (1,-1,0)$$
Since $n_1$ is not a scalar multiple of $n_2$, the planes are **not parallel**.

2. Angle $\theta$ between planes:
$$\cos\theta = \frac{|n_1 \cdot n_2|}{\|n_1\| \|n_2\|} = \frac{|1(1) + 1(-1) + 1(0)|}{\sqrt{1^2+1^2+1^2} \cdot \sqrt{1^2+(-1)^2+0^2}} = \frac{0}{\sqrt{3}\sqrt{2}} = 0$$
$$\theta = \arccos(0) = 90^\circ \quad \left(\frac{\pi}{2} \text{ rad}\right)$$

3. Explanation:
The angle between two planes is defined as the acute angle between their normal vectors. Since normal vectors are perpendicular to their respective planes, tilting a plane by an angle $\theta$ tilts its normal vector by the exact same angle.
