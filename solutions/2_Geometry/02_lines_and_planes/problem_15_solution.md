## Question

Let

$$L:p+tv,\qquad \Pi:n\cdot x=d.$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Solution

Substituting line equation $x(t) = p + tv$ into plane equation $n \cdot x = d$ yields:
$$(n \cdot v)t = d - n \cdot p$$

1. **Case 1: Single Intersection Point**
- **Condition:** $n \cdot v \neq 0$.
- **Example:** $L: (x,y,z) = (0,0,0) + t(1,0,1)$ and $\Pi: z = 2$ ($n=(0,0,1), d=2$).
  $n \cdot v = 1 \neq 0 \implies t = 2 \implies \text{Intersection point } (2,0,2)$.

2. **Case 2: Parallel with No Common Points**
- **Condition:** $n \cdot v = 0$ AND $n \cdot p \neq d$.
- **Example:** $L: (x,y,z) = (0,0,1) + t(1,0,0)$ and $\Pi: z = 0$ ($n=(0,0,1), d=0$).
  $n \cdot v = 0$, but $n \cdot p = 1 \neq 0 \implies \text{No intersection (strictly parallel)}$.

3. **Case 3: Line Contained in Plane**
- **Condition:** $n \cdot v = 0$ AND $n \cdot p = d$.
- **Example:** $L: (x,y,z) = (1,1,0) + t(1,-1,0)$ and $\Pi: x+y = 2$ ($n=(1,1,0), d=2$).
  $n \cdot v = 1(1) + 1(-1) = 0$ and $n \cdot p = 1(1) + 1(1) = 2 = d \implies \text{Entire line lies in plane}$.
