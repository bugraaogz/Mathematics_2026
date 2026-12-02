## Question

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\ \mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\ \mathrm{PLN/m}$. The budget is $30\,000\ \mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

- definition of variables and units,
- mathematical model,
- domain resulting from the problem statement,
- computation of the derivative,
- determination and verification of the optimum,
- interpretation of the result,
- graph of the objective function,
- numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

## Solution

1. **Variables & Units:**
   - $x$: length of parallel side [m]
   - $y$: length of two perpendicular sides [m]
   - $A$: area of exhibition room [$\mathrm{m}^2$]

2. **Mathematical Model:**
   - Cost constraint: $500x + 300(2y) = 30000 \implies 500x + 600y = 30000 \implies 5x + 6y = 300$.
   - Express $y$ in terms of $x$: $y = \frac{300 - 5x}{6} = 50 - \frac{5}{6}x$.
   - Objective function: $A(x) = xy = x\left(50 - \frac{5}{6}x\right) = 50x - \frac{5}{6}x^2$.

3. **Domain:**
   $x > 0$ and $y > 0 \implies 50 - \frac{5}{6}x > 0 \implies x < 60$. Thus, $D_A = (0, 60)$.

4. **Derivative & Optimum:**
   $$A'(x) = 50 - \frac{5}{3}x = 0 \implies \frac{5}{3}x = 50 \implies x = 30\,\mathrm{m}$$
   Corresponding perpendicular side length: $y = 50 - \frac{5}{6}(30) = 25\,\mathrm{m}$.
   Since $A''(x) = -\frac{5}{3} < 0$, $x = 30\,\mathrm{m}$ yields a strict maximum area.
   Maximum area: $A(30) = 30 \times 25 = 750\,\mathrm{m}^2$.

5. **Interpretation & Numerical Verification:**
   - Dimensions for optimal space usage: $30\,\mathrm{m}$ parallel to wall, $25\,\mathrm{m}$ perpendicular to wall.
   - Near-optimum comparison:
     - For $x = 24\,\mathrm{m} \implies y = 30\,\mathrm{m} \implies A = 720\,\mathrm{m}^2$
     - For $x = 30\,\mathrm{m} \implies y = 25\,\mathrm{m} \implies A = 750\,\mathrm{m}^2$ (Optimal)
     - For $x = 36\,\mathrm{m} \implies y = 20\,\mathrm{m} \implies A = 720\,\mathrm{m}^2$

6. **Modeling vs. Execution:**
   - **Modeling:** Translating room costs into budget equations, formulating $A(x)$, identifying domain limits, and contextualizing dimensions.
   - **Execution:** Calculating $A'(x) = 0$, evaluating $A''(x)$, and arithmetic verification.
