## Question

Perform a complete analysis of

$$f(x)=\frac{\ln x}{x},\qquad x>0.$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

## Solution

1. Domain: $D_f = (0, \infty)$. Zeros: $f(x) = 0 \iff \ln x = 0 \iff x = 1$. Point: $(1,0)$.
2. Boundary behavior:
   - Near $x \to 0^+$: $\lim_{x\to 0^+} \frac{\ln x}{x} = \frac{-\infty}{0^+} = -\infty \implies$ Vertical asymptote $x = 0$.
   - As $x \to \infty$: $\lim_{x\to \infty} \frac{\ln x}{x} = \lim_{x\to \infty} \frac{1/x}{1} = 0 \implies$ Horizontal asymptote $y = 0$.
3. Derivative and monotonicity:
   $$f'(x) = \frac{\frac{1}{x} \cdot x - \ln x \cdot 1}{x^2} = \frac{1 - \ln x}{x^2} = 0 \implies \ln x = 1 \implies x = e$$
   - Strictly increasing on $(0, e)$; strictly decreasing on $(e, \infty)$.
   - **Global Maximum:** At $x = e$, with value $f(e) = \frac{1}{e} \approx 0.368$.
4. Necessary information for sketch:
   Vertical asymptote $x=0$, zero at $(1,0)$, peak at $\left(e, \frac{1}{e}\right)$, and decay towards horizontal asymptote $y=0$.
