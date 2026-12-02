## Question

Compute

$$\lim_{x\to0}\frac{1-\cos x}{x^2}.$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Solution

1. Apply the trigonometric half-angle identity $1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$:
$$\lim_{x\to0}\frac{1-\cos x}{x^2} = \lim_{x\to0}\frac{2\sin^2\left(\frac{x}{2}\right)}{x^2}$$

2. Rearrange terms to match the fundamental limit $\lim_{u\to0}\frac{\sin u}{u} = 1$:
$$\lim_{x\to0} 2 \cdot \frac{\sin^2\left(\frac{x}{2}\right)}{4 \cdot \left(\frac{x}{2}\right)^2} = \frac{2}{4} \cdot \lim_{x\to0} \left(\frac{\sin(x/2)}{x/2}\right)^2 = \frac{1}{2} \cdot (1)^2 = \frac{1}{2}$$
