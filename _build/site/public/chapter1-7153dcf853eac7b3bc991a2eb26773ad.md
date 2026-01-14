# Newton’s Method

Newton’s method is used to find roots of equations.

## Iteration Formula

$$
\begin{align}
x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}
\label{eq:newton}
\end{align}
$$

From equation {eq}`eq:newton`, we define the iteration.

:::{theorem} Quadratic Convergence
If $f'(x^\*) \neq 0$, Newton’s method converges quadratically.
:::

:::{proof}
Using Taylor expansion of $f(x)$ around $x^\*$.
:::
