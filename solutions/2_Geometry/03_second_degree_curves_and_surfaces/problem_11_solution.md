## Question

Compare

$$x^2+y^2-z^2=1$$

and

$$x^2+y^2-z^2=-1.$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

1. Surface 1: $x^2+y^2-z^2=1$ (**Hyperboloid of One Sheet**):
   - **Cross-sections $z=c$:** $x^2+y^2 = 1+c^2$.
   - Cross-sections exist for **all** $c \in \mathbb{R}$. They are circles with radius $R(c) = \sqrt{1+c^2}$. The minimum radius is $R(0) = 1$ at $z=0$, expanding continuously as $|z| \to \infty$. It forms a single connected surface.

2. Surface 2: $x^2+y^2-z^2=-1 \iff z^2 - x^2 - y^2 = 1$ (**Hyperboloid of Two Sheets**):
   - **Cross-sections $z=c$:** $x^2+y^2 = c^2-1$.
   - Cross-sections exist **only** for $|c| \ge 1$. For $|c|<1$, no real points exist. At $z=\pm 1$, the cross-sections are single points $(0,0,\pm 1)$. For $|c|>1$, they are circles of radius $R(c) = \sqrt{c^2-1}$. It forms two completely separated sheets (upper $z \ge 1$ and lower $z \le -1$).
