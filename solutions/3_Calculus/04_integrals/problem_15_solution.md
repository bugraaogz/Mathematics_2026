## Question

Given $F'(x)=2xe^{x^2}$ and $F(0)=3$, recognize the method needed, find the family of antiderivatives, apply the initial condition, and verify.

## Solution

Finding $F(x)$ requires algebraic substitution ($u=x^2, du=2x\,dx$). Integrating gives the general family:

$$F(x)=\int 2xe^{x^2}\,dx=\int e^u\,du=e^{x^2}+C.$$

Applying the initial condition $F(0)=3$:

$$F(0)=e^0+C=1+C=3 \implies C=2.$$

Thus, the specific function is $F(x)=e^{x^2}+2$.

Differentiation verifies the result: $F'(x)=e^{x^2}\cdot 2x=2xe^{x^2}$, and substituting $x=0$ yields $F(0)=e^0+2=3$.
