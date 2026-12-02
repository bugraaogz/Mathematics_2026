## Question

Compare $\int_{-2}^{2}x\,dx$ and $\int_{-2}^{2}|x|\,dx$, predicting results from symmetry and a sketch before calculating.

## Solution

The function $f(x)=x$ is odd ($f(-x)=-f(x)$), so its integral over the symmetric interval $[-2,2]$ vanishes by cancellation ($0$). The function $g(x)=|x|$ is even ($g(-x)=g(x)$), so its integral equals twice the integral over $[0,2]$, yielding $2(2)=4$.

Calculating explicitly confirms the predictions:

$$\int_{-2}^2 x\,dx=\left[\frac{x^2}{2}\right]_{-2}^2=\frac42-\frac42=0,$$

$$\int_{-2}^2 |x|\,dx=\int_{-2}^0 (-x)\,dx+\int_0^2 x\,dx=\left[-\frac{x^2}{2}\right]_{-2}^0+\left[\frac{x^2}{2}\right]_0^2=2+2=4.$$

Odd functions cancel positive and negative regions over symmetric intervals, whereas the absolute value reflects negative regions above the axis, doubling the accumulative area.
