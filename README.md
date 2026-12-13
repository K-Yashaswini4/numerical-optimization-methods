# Numerical Optimization Methods

Python implementations of standard unconstrained optimization methods. They are compared on convex and non-convex test functions, including the ill-conditioned Rosenbrock function.

Lab coursework, Optimization, IIT Bombay.

## Notebooks

| Notebook | Topic |
|---|---|
| `lab_1_Q2.ipynb` | Brute-force grid search in one and two dimensions; accuracy against grid resolution |
| `lab_1_Q3.ipynb` | Gradient descent on the Rosenbrock function |
| `lab_1_Q4.ipynb` | Newton's method with an analytic Hessian; stopping tolerance from $10^{-1}$ to $10^{-12}$ |
| `lab_2_Q1.ipynb` | Gradient descent with a fixed step size and with exact line search |
| `lab2_2.ipynb` | Gradient descent with backtracking (Armijo) line search |
| `lab_2_4.ipynb` | Exact-line-search gradient descent against Newton's method: iterations and run time |

## What is compared

- Number of iterations to converge as the tolerance is tightened.
- Iterate trajectories on contour plots of each function.
- The effect of conditioning (the Rosenbrock parameter $b$) on gradient descent and on Newton's method.
- Step-size rules: fixed, exact line search and backtracking.

## Running

```bash
pip install numpy matplotlib jupyter
jupyter notebook
```
