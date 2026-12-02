## Question

Assume the model

$$N(t)=N_0e^{kt},\qquad k>0.$$

1. Verify by differentiation that the model satisfies the relation $N'(t)=kN(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

## Solution

1. Verification by differentiation:
$$N'(t) = \frac{d}{dt}\left(N_0 e^{kt}\right) = N_0 \cdot (k e^{kt}) = k \left(N_0 e^{kt}\right) = k N(t)$$

2. Doubling time $T_d$:
Set $N(T_d) = 2N_0$:
$$N_0 e^{k T_d} = 2N_0 \implies e^{k T_d} = 2 \implies k T_d = \ln 2 \implies T_d = \frac{\ln 2}{k}$$

3. Independence from $N_0$:
Initial population $N_0$ cancels out algebraically when setting up the ratio $\frac{N(T_d)}{N_0} = 2$. Because exponential growth rate is strictly proportional to the instantaneous population size, doubling any quantity takes the exact same duration regardless of its initial magnitude.
