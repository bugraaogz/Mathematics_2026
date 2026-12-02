## Question

For

$$f(x)=e^{2x-3}+5^x$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

## Solution

1. Compute the derivative:
$$f'(x) = \frac{d}{dx}\left(e^{2x-3}\right) + \frac{d}{dx}\left(5^x\right) = 2e^{2x-3} + 5^x \ln 5$$

2. Explanation of factors:
   - **Factor $2$ in first term:** Arises from applying the chain rule to $e^{g(x)}$, where $g(x) = 2x-3 \implies g'(x) = 2$.
   - **Factor $\ln 5$ in second term:** Arises because the general exponential function $a^x$ can be rewritten as $e^{x \ln a}$. Differentiating $e^{x \ln 5}$ yields $5^x \ln 5$.
