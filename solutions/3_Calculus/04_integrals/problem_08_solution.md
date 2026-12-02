## Question

Compute $\int x\cos x\,dx$, justifying why $x$ is differentiated and $\cos x$ is integrated in integration by parts.

## Solution

We choose $u=x$ so that differentiation simplifies it to $1$, whereas integrating $v'=\cos x$ produces $\sin x$ without increasing the polynomial power of $x$. Differentiating $\cos x$ instead would leave a power of $x$ in the remaining integral.

Let $u=x$ and $v'=\cos x$, so $u'=1$ and $v=\sin x$. Integration by parts gives

$$\int x\cos x\,dx=x\sin x-\int 1\cdot\sin x\,dx=x\sin x+\cos x+C.$$

Differentiating checks the calculation:

$$(x\sin x+\cos x+C)'=\sin x+x\cos x-\sin x=x\cos x.$$
