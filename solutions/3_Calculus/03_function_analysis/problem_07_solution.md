## Question

On $[0,2\pi]$, find the intervals of monotonicity and the extrema of

$$f(x)=\sin x+\cos x.$$

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

## Solution

1. First derivative and critical points on $[0, 2\pi]$:
$$f'(x) = \cos x - \sin x = 0 \implies \tan x = 1 \implies x_1 = \frac{\pi}{4}, \quad x_2 = \frac{5\pi}{4}$$

2. Monotonicity:
   - On $\left[0, \frac{\pi}{4}\right)$: $f'(x) > 0 \implies f(x)$ is strictly increasing.
   - On $\left(\frac{\pi}{4}, \frac{5\pi}{4}\right)$: $f'(x) < 0 \implies f(x)$ is strictly decreasing.
   - On $\left(\frac{5\pi}{4}, 2\pi\right]$: $f'(x) > 0 \implies f(x)$ is strictly increasing.

3. Function values at critical points and endpoints:
   - Left endpoint: $f(0) = \sin(0) + \cos(0) = 1$
   - Critical point $x = \frac{\pi}{4}$: $f\left(\frac{\pi}{4}\right) = \frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2} = \sqrt{2} \approx 1.414$ (**Global Maximum**)
   - Critical point $x = \frac{5\pi}{4}$: $f\left(\frac{5\pi}{4}\right) = -\frac{\sqrt{2}}{2} - \frac{\sqrt{2}}{2} = -\sqrt{2} \approx -1.414$ (**Global Minimum**)
   - Right endpoint: $f(2\pi) = \sin(2\pi) + \cos(2\pi) = 1$
