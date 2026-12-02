## Question

Compute $\int\frac{2x}{x^2+5}\,dx$, identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

## Solution

Set $u=x^2+5$, so $du=2x\,dx$. The numerator is precisely the derivative of the denominator, which recognizes the integral as matching the standard logarithmic pattern. Substituting yields

$$\int\frac{2x}{x^2+5}\,dx=\int\frac{du}{u}=\ln|x^2+5|+C.$$

Because $x^2+5>0$ for all real numbers $x$, the absolute value signs can be dropped, giving $\ln(x^2+5)+C$.

The logarithm appears because the antiderivative of $1/u$ is $\ln|u|$. Differentiation verifies the result:

$$\left(\ln(x^2+5)+C\right)'=\frac{1}{x^2+5}\cdot 2x=\frac{2x}{x^2+5}.$$
