## Question

Reduce

$$4x^2+9y^2-16x+18y-11=0$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

1. Group terms and complete the squares:
   $$4(x^2 - 4x) + 9(y^2 + 2y) = 11$$
   $$4(x-2)^2 - 16 + 9(y+1)^2 - 9 = 11$$
   $$4(x-2)^2 + 9(y+1)^2 = 36$$

2. Divide by 36 to obtain canonical form:
   $$\frac{(x-2)^2}{9} + \frac{(y+1)^2}{4} = 1$$
   - **Center:** $C = (2, -1)$
   - **Semiaxes:** $a = \sqrt{9} = 3$, $b = \sqrt{4} = 2$

3. Verification of center substitution:
   Substituting $C(2,-1)$ into the LHS of $4(x-2)^2 + 9(y+1)^2 - 36 = 0$:
   $$4(2-2)^2 + 9(-1+1)^2 - 36 = 0 + 0 - 36 = -36$$
   This is consistent because evaluating at the center makes both squared terms zero, leaving $-36$, matching $-RHS$.
