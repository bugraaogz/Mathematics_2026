## Question

Compute $\int xe^x\,dx$, write the product rule for differentiation to explain integration by parts, and verify the result.

## Solution

The product rule $(uv)'=u'v+uv'$ integrates to $uv=\int u'v\,dx+\int uv'\,dx$, which rearranges to the integration-by-parts formula $\int uv'\,dx=uv-\int u'v\,dx$.

Let $u=x$ and $v'=e^x$, so $u'=1$ and $v=e^x$. Applying the formula gives

$$\int xe^x\,dx=xe^x-\int 1\cdot e^x\,dx=xe^x-e^x+C=(x-1)e^x+C.$$

Differentiating verifies the result:

$$\left((x-1)e^x+C\right)'=1\cdot e^x+(x-1)e^x=xe^x.$$
