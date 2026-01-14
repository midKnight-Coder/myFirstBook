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

:::{admonition} Definition (Convergence)
:class: definition

A sequence $\{x_n\}$ converges to $x$ if  
$\lim_{n \to \infty} x_n = x$.
:::


:::{admonition} Theorem (Newton Convergence)
:class: theorem

If $f'(x) \neq 0$, Newton’s method converges quadratically.
:::


:::{admonition} Proof
:class: proof

Using Taylor expansion of $f(x)$ around $x$, the result follows.
:::


## Iteration Formula 2
