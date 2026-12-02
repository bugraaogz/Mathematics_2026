## Question

Point $A$ lies on one bank of a river of width $100$ m, and point $B$ lies on the other bank, $500$ m along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

## Solution

1. Cost function setup:
Let $x$ be the distance downstream along the opposite bank where the cable exits the water ($0 \le x \le 500$).
Underwater cable length: $d_w = \sqrt{100^2 + x^2} = \sqrt{10000 + x^2}$.
Land cable length: $d_l = 500 - x$.
Let unit land cost be $C$. Total cost function $K(x)$:
$$K(x) = C \left( 2\sqrt{10000 + x^2} + (500 - x) \right)$$

2. Domain: $D_K = [0, 500]$.

3. Minimization:
$$K'(x) = C \left( \frac{2x}{\sqrt{10000 + x^2}} - 1 \right) = 0 \implies \frac{2x}{\sqrt{10000 + x^2}} = 1$$
$$2x = \sqrt{10000 + x^2} \implies 4x^2 = 10000 + x^2 \implies 3x^2 = 10000 \implies x = \frac{100}{\sqrt{3}} \approx 57.74\,\mathrm{m}$$

Evaluating critical point and boundary endpoints:
- $K(0) = C(200 + 500) = 700C$
- $K(500) = C(2\sqrt{260000} + 0) \approx 1019.8C$
- $K\left(\frac{100}{\sqrt{3}}\right) = C\left(500 + 100\sqrt{3}\right) \approx 673.2C$

Minimum cost is achieved when the cable emerges from the water $x = \frac{100}{\sqrt{3}} \approx 57.7\,\mathrm{m}$ downstream.
