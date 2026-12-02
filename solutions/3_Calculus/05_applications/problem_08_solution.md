## Question

The rate at which requests arrive at a server during the first 5 minutes is described by the function

$$r(t)=100+20t\quad [\mathrm{requests/min}],\qquad 0\le t\le5.$$

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

## Solution

1. Total requests $R$:
$$R = \int_0^5 (100 + 20t)\,dt = \left[100t + 10t^2\right]_0^5 = 500 + 250 = 750\,\text{requests}$$

2. Average arrival rate $r_{\text{avg}}$:
$$r_{\text{avg}} = \frac{1}{5-0} \int_0^5 r(t)\,dt = \frac{750}{5} = 150\,\text{requests/min}$$

3. Comparison with endpoints:
$$r(0) = 100,\qquad r(5) = 100 + 20(5) = 200$$
Notice $r_{\text{avg}} = 150 = \frac{100 + 200}{2} = \frac{r(0) + r(5)}{2}$.
Because $r(t)$ increases linearly with time, the average rate over the interval is precisely the arithmetic mean of its initial and final values.
