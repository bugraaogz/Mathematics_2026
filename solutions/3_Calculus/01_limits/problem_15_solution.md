## Question

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

1. Sequence analysis: $a_n = \frac{4n^2-3n+1}{2n^2+5n-7}$ (from Exercise 1)
   - $n = 10 \implies a_{10} \approx 1.5267$
   - $n = 100 \implies a_{100} \approx 1.9373$
   - $n = 1000 \implies a_{1000} \approx 1.9935$
   - Analytical limit: $L = 2$. The computed values approach $2$ as $n \to \infty$.

2. Function analysis: $f(x) = \frac{x^2-4x+3}{x-3}$ near $x=3$ (from Exercise 7)
   - Left approach ($x \to 3^-$): $f(2.9) = 1.9$, $f(2.99) = 1.99$, $f(2.999) = 1.999$
   - Right approach ($x \to 3^+$): $f(3.1) = 2.1$, $f(3.01) = 2.01$, $f(3.001) = 2.001$
   - Analytical limit: $L = 2$. The numerical values approach $2$ symmetrically.

3. Why empirical observations and sketches are not proofs:
   - **Sampling limitations:** A finite table tests only a few specific points. It cannot detect micro-oscillations or sudden jumps occurring between sampled values (e.g., functions like $\sin(\pi/x)$).
   - **Resolution limits:** Visual sketches cannot display behavior at arbitrarily small scales or infinite distances.
   - **Need for mathematical proof:** A formal proof ($\epsilon$-$N$ or $\epsilon$-$\delta$) establishes that the behavior holds for *all* points within a given neighborhood, which empirical data alone can never guarantee.
