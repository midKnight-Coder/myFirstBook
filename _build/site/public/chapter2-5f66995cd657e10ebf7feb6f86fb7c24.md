---
execute: true
---



# Chapter 2:Computer Arithmetic



This is my Second chapter.



## Python Code with copy Button



```python
def f(x):
    return x**2 - 2
```



## Newton’s Method (Python)

We implement the iteration

$$
x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}
$$

:::{code-cell} python
import math

def newton(f, df, x0, n=5):
    x = x0
    for i in range(n):
        x = x - f(x)/df(x)
        print(f"Iter {i+1}: x = {x}")

f = lambda x: x**2 - 2
df = lambda x: 2*x

newton(f, df, x0=1.0)
:::


This is second Code Cell
:::{code-cell} python
for i in range(10):
    print(i)
:::


