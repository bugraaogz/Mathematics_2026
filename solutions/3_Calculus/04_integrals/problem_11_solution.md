## Question

For $\int\sin(3x)\,dx$, $\int x\ln x\,dx$, and $\int\frac{x}{\sqrt{x^2+1}}\,dx$, state the chosen method and recognition reason, then compute.

## Solution

1. For $\int\sin(3x)\,dx$, we choose linear substitution $u=3x$ ($du=3\,dx$) because the argument is a linear expression:

$$\int\sin(3x)\,dx=\frac13\int\sin u\,du=-\frac13\cos(3x)+C.$$

2. For $\int x\ln x\,dx$, we choose integration by parts ($u=\ln x, v'=x \implies u'=1/x, v=x^2/2$) because it is a product of a logarithmic and a polynomial function:

$$\int x\ln x\,dx=\frac{x^2}{2}\ln x-\int\frac{x^2}{2}\cdot\frac1x\,dx=\frac{x^2}{2}\ln x-\frac{x^2}{4}+C.$$

3. For $\int\frac{x}{\sqrt{x^2+1}}\,dx$, we choose substitution $u=x^2+1$ ($du=2x\,dx$) because the numerator contains the derivative of the inner quadratic expression:

$$\int\frac{x}{\sqrt{x^2+1}}\,dx=\frac12\int u^{-1/2}\,du=u^{1/2}+C=\sqrt{x^2+1}+C.$$
