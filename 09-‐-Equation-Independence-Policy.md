MathLab enforces strict equation independence.

This is not optional.

---

## Why Independence Matters

Dependent equations cause:

- Singular Jacobian  
- Ill-conditioned systems  
- False convergence  
- Solver instability  

A stable solve requires a full-rank Jacobian.

---

## Mathematical Requirement

The Jacobian matrix:

    J = ∂F / ∂x

Must be full rank at the solution.

If:

    rank(J) < number_of_variables

The system is structurally invalid.

---

## Common Dependency Mistakes

### 1. Redundant Total Mass Balance

If all species balances are written, total mass balance is already implied.

Do not add both.

---

### 2. Duplicate Energy Constraints

Adiabatic assumption + fixed heat duty = overconstraint.

---

### 3. Composition Normalization Errors

If solving species flow rates directly, do not also enforce:

    sum(y_i) = 1

Unless composition is parameterized consistently.

---

## Policy Rules

1. Every equation must add new physical information.  
2. No equation may be a rearrangement of another.  
3. Units must document how many equations they contribute.  
4. Degrees of freedom must be manually explainable.  

---

## Planned Enforcement Tools

Future additions may include:

- Numerical rank checks  
- Automatic DOF reporting  
- Jacobian condition number warnings  

---

Equation independence is the foundation of a stable solver.

Without it, convergence is accidental.
