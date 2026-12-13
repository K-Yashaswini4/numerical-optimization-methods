# 📉 Numerical Optimization Methods

Python implementations of core **unconstrained optimization algorithms**, compared on convex and non-convex test functions, including the ill-conditioned **Rosenbrock** function, with convergence plots and trajectory visualisations.

> Coursework labs · Optimization, IIT Bombay

---

## 🧮 Algorithms implemented

| Method | Notebook |
|---|---|
| Brute-force grid search (1-D and 2-D) and accuracy vs. ε trade-off | `lab_1_Q2.ipynb` |
| Gradient descent on the Rosenbrock function | `lab_1_Q3.ipynb` |
| **Newton's method** with an analytic Hessian, stopping tolerance swept from 10⁻¹ to 10⁻¹² | `lab_1_Q4.ipynb` |
| Gradient descent: **fixed step vs. exact line search** | `lab_2_Q1.ipynb` |
| Gradient descent with **backtracking (Armijo) line search** | `lab2_2.ipynb` |
| Exact-line-search gradient descent vs. **Newton's method**: iterations and runtime | `lab_2_4.ipynb` |

## 📊 What's analysed

- Iterations to convergence vs. tolerance
- Optimisation trajectories over contour plots
- Effect of conditioning (Rosenbrock parameter *b*) on gradient descent vs. Newton
- Step-size selection: fixed, exact and backtracking

## ▶️ Running

```bash
pip install numpy matplotlib jupyter
jupyter notebook
```

## 🧰 Tech

`Python` · `NumPy` · `Matplotlib`
