## Question

The velocity of a car during the first five seconds is described by the function

$$v(t)=4t+2\quad [\mathrm{m/s}].$$

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

## Solution

1. Distance traveled calculation:
$$s = \int_0^5 (4t+2)\,dt = \left[2t^2 + 2t\right]_0^5 = 2(25) + 2(5) = 60\,\mathrm{m}$$

2. Explanation:
By definition, velocity is the rate of change of position ($v(t) = s'(t)$). The Fundamental Theorem of Calculus establishes that integrating $s'(t)$ over $[a,b]$ accumulates instantaneous changes to give net position displacement $s(b) - s(a)$.

3. Negative velocity scenario:
If $v(t)$ took negative values, the standard integral $\int_a^b v(t)\,dt$ would calculate **net displacement** (where backward movement cancels forward movement). To find total physical **distance traveled**, one would instead integrate the speed $\int_a^b |v(t)|\,dt$.
