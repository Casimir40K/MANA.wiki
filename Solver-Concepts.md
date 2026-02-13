# Solver Concepts

MathLab solves a global nonlinear system:

   $ F(x) = 0 $

Where:

- `x` = global variable vector  
- `F` = global residual vector  

Every unit contributes equations. The solver handles everything simultaneously.

---

## Global Variable Vector

The variable vector may include:

### Stream Variables

- Temperature (T)
- Pressure (P)
- Total molar flow (ṅ)
- Species flow rates or compositions

### Unit Variables

- Heat duty (Q)
- Reaction extent (ξ)
- Split fractions (φ)

Every variable must be declared and indexed. Nothing exists outside the global vector.

---

## Residual Vector Construction

Each unit appends residual equations.

Example for a mixer:

- Component balances  
- Energy balance  

Units do not solve locally. They only return residual values.

The solver sees one large vector of equations.

---

## Degrees of Freedom

A flowsheet is solvable when:

    number of variables = number of independent equations

If there are too many equations:
- The Jacobian becomes singular  
- The solver fails  

If there are too few equations:
- Infinite solutions exist  
- The solver drifts  

MathLab does not automatically correct this. The structure must be valid.

---

## Solver Backend

Currently:

- MATLAB `fsolve`
- Trust-region-dogleg algorithm (default)

Future development may include:

- Custom Newton solvers  
- Analytical Jacobians  
- Sparse Jacobian support  

---

## Convergence Criteria

Typical convergence conditions:

- Residual norm below tolerance  
- Maximum absolute residual below threshold  
- Iteration limit not exceeded  

After solving, residuals are ranked to help diagnose imbalance.

---

The solver enforces mathematics. The units enforce physics.
