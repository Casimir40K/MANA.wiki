MathLab is equation-based. Small structural changes can unintentionally alter solver behavior.

Regression testing ensures that:

- Physics is preserved
- Equation independence remains intact
- Numerical stability does not degrade over time

---

## Why Regression Matters

In nonlinear systems, a minor change can:

- Alter Jacobian conditioning
- Introduce hidden equation dependency
- Shift convergence basins
- Create subtle energy imbalance

Regression testing protects against silent structural damage.

---

## Validation vs Regression

Validation answers:

> Is the physics correct?

Regression answers:

> Did something break compared to before?

Both are required.

---

## Core Validation Categories

### 1. Mass Conservation

For any steady-state flowsheet:

$$
\sum \dot{n}_{in} = \sum \dot{n}_{out}
$$

Per species:

$$
\sum \dot{n}_{in,i} = \sum \dot{n}_{out,i}
$$

Violation indicates structural error.

---

### 2. Energy Conservation

For adiabatic systems:

$$
\sum \dot{n}_{in} h_{in} = \sum \dot{n}_{out} h_{out}
$$

Energy drift often indicates:

- Incorrect Cp integration
- Reference state inconsistency
- Double energy balance

---

### 3. Reactor Stoichiometry

For reactions:

$$
\dot{n}_{out,i} = \dot{n}_{in,i} + \nu_i \xi
$$

Elemental conservation must hold exactly.

---

## Recommended Test Structure

Create:

    /tests/regression/

Each test should:

1. Load a fixed flowsheet
2. Solve
3. Compare:
   - Key stream values
   - Heat duties
   - Reaction extents
   - Residual norm

Use tolerance bands rather than exact equality.

---

## Golden Case Philosophy

Maintain a small number of:

- Simple mixer case
- Heater case
- Single-reaction adiabatic reactor
- Multi-unit flowsheet

These become structural benchmarks.

---

## When to Run Regression

Run regression after:

- Adding new unit type
- Modifying thermodynamics
- Changing solver configuration
- Refactoring variable indexing

---

Regression is structural insurance.  
Without it, solver behavior will slowly drift.
