## Question

For $F(x)=\int_0^x(t^2+1)\,dt$, find $F(x)$, compute $F'(x)$, compare with the integrand, and explain area accumulation.

## Solution

Evaluating the definite integral explicitly yields

$$F(x)=\left[\frac{t^3}{3}+t\right]_0^x=\frac{x^3}{3}+x.$$

Differentiating gives $F'(x)=\frac{d}{dx}\left(\frac{x^3}{3}+x\right)=x^2+1$, which recovers the original integrand $f(x)=x^2+1$.

This demonstrates the Fundamental Theorem of Calculus. As $x$ moves right by a small step $\Delta x$, the new area strip added has height $f(x)$ and width $\Delta x$. Therefore, the height $f(x)$ represents the local instantaneous rate of increase of the accumulated area $F(x)$.
