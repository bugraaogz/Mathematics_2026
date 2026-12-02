## Question

Reduce

$$x^2+y^2+z^2-4x+2y-6z-2=0$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

## Solution

1. Complete the squares in 3D:
   $$(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) - 4 - 1 - 9 - 2 = 0$$
   $$(x-2)^2 + (y+1)^2 + (z-3)^2 = 16$$

2. Canonical parameters:
   - **Center:** $C = (2, -1, 3)$
   - **Radius:** $R = \sqrt{16} = 4$

3. Two points check:
   - **Point $P_1(6, -1, 3)$:**
     - *Canonical:* $(6-2)^2 + (-1+1)^2 + (3-3)^2 = 16 + 0 + 0 = 16$ (Satisfied)
     - *Original:* $36 + 1 + 9 - 24 - 2 - 18 - 2 = 0$ (Satisfied)
   - **Point $P_2(2, 3, 3)$:**
     - *Canonical:* $(2-2)^2 + (3+1)^2 + (3-3)^2 = 0 + 16 + 0 = 16$ (Satisfied)
     - *Original:* $4 + 9 + 9 - 8 + 6 - 18 - 2 = 0$ (Satisfied)
