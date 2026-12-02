## Question

A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

1. Proposed Equation:
   $$z = x^2 + y^2$$

2. Justification:
   - **Property 1 ($z=0$ is a point):** Setting $z=0$ gives $x^2+y^2=0 \implies x=0, y=0$, which corresponds uniquely to the single point $(0,0,0)$.
   - **Property 2 ($z>0$ gives circles of increasing radius):** For $z=c>0$, the equation becomes $x^2+y^2=c$, describing a circle of radius $R = \sqrt{c}$. As $c$ increases, $R$ increases continuously.
   - **Property 3 (Vertical cross-sections are parabolas):** A vertical plane through the $Oz$ axis at angle $\theta$ can be parameterized by $x = r\cos\theta, y = r\sin\theta$. Substituting gives $z = r^2\cos^2\theta + r^2\sin^2\theta = r^2$, which is a parabola opening upwards.
