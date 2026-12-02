## Question

For

$$f(x)=e^{\sin(x^2)}$$

compute the derivative. First write the layers

$$x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}$$

and explain why differentiation moves through them in the reverse order.

## Solution

1. Layer decomposition:
   - Innermost layer 1: $u(x) = x^2 \implies u' = 2x$
   - Middle layer 2: $v(u) = \sin u \implies v' = \cos u$
   - Outermost layer 3: $w(v) = e^v \implies w' = e^v$

2. Derivative computation via Chain Rule:
$$f'(x) = w'(v) \cdot v'(u) \cdot u'(x) = e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x = 2x \cos(x^2) e^{\sin(x^2)}$$

3. Reverse order explanation:
Differentiation evaluates how a change in the input variable $x$ propagates through the function stack. The outermost function $e^v$ is affected first by its argument, which in turn depends on $\sin(u)$, which finally depends on $x^2$. Thus, differentiation processes rates of change from the outermost layer inward.
