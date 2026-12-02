## Question

Analyze

$$\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.$$

For each sequence, describe the type of behavior and justify your answer.

## Solution

1. $\left(\frac{2}{3}\right)^n$:
   - **Behavior:** Converges monotonically to $0$.
   - **Justification:** It is a geometric sequence with base $r = \frac{2}{3}$. Since $|r| < 1$, $\lim_{n\to\infty} r^n = 0$.

2. $\left(\frac{3}{2}\right)^n$:
   - **Behavior:** Diverges monotonically to $+\infty$.
   - **Justification:** Geometric sequence with base $r = \frac{3}{2} > 1$.

3. $(-1)^n$:
   - **Behavior:** Diverges by bounded oscillation.
   - **Justification:** The terms alternate indefinitely between $-1$ and $1$. It does not settle on any single real value.

4. $\frac{(-1)^n}{n}$:
   - **Behavior:** Converges to $0$ by oscillation (decaying amplitude).
   - **Justification:** Since $-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}$ and $\lim_{n\to\infty} \pm \frac{1}{n} = 0$, the Squeeze Theorem forces the limit to be $0$. Oscillation alone does not prevent convergence if the amplitude vanishes.
