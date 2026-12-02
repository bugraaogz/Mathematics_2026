## Question

Compute

$$\lim_{n\to\infty}\left(1+\frac1n\right)^n.$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

1. Limit definition:
$$\lim_{n\to\infty}\left(1+\frac1n\right)^n = e \approx 2.71828182845...$$

2. Calculated values for increasing $n$:
   - $n = 1$: $(1 + 1)^1 = 2.0000$
   - $n = 10$: $(1 + 0.1)^{10} \approx 2.5937$
   - $n = 100$: $(1 + 0.01)^{100} \approx 2.7048$
   - $n = 1000$: $(1 + 0.001)^{1000} \approx 2.7169$

3. Comparison and explanation:
The calculated terms are strictly increasing and bounded above, approaching Euler's number $e$. However, computing a finite set of terms does not constitute a proof because empirical observations cannot rule out subsequent divergence, sudden oscillation, or settling at a different boundary for much larger values of $n$. Rigorous mathematical proof requires proving general properties (such as monotonicity and upper bounds) for all $n \in \mathbb{N}$.
