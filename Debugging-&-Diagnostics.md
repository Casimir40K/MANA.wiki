MathLab is intentionally transparent. When something fails, it should fail in a way that can be diagnosed.

This page describes how to systematically debug a non-converging or structurally invalid flowsheet.

---

## Residual Ranking Output

After a solve attempt, MathLab ranks residuals by magnitude.

Typical output:

    [ 12] Reactor eq 3 : -1.824e-03
    [  5] Mixer eq 1   :  7.102e-04

This tells you:

- Which equation
- Which unit
- The magnitude of imbalance

Always start with the largest residual.

---

## Structured Debugging Workflow

### Step 1 — Identify the Largest Residual

Large residuals often indicate:

- Missing variable fixing
- Overconstraint
- Incorrect thermodynamic data
- Bad initial guesses

---

### Step 2 — Check Degrees of Freedom

Verify:

$$
N_{\text{variables}} = N_{\text{independent equations}}
$$

If not, the solver is trying to fix a structural mistake.

---

### Step 3 — Inspect Unit Equations

For the problematic unit:

- Count equations
- Count internal variables
- Verify independence

Check for accidental redundancy.

---

### Step 4 — Inspect Thermodynamics

Energy imbalances often arise from:

- Incorrect reference enthalpy
- Cp polynomial mistakes
- Unit mismatch (kJ vs J)

Ensure enthalpy is consistently defined:

$$
h(T) = h_{ref} + \int_{T_{ref}}^{T} C_p(T)\, dT
$$

---

## Common Failure Modes

### 1. Singular Matrix

Usually caused by:

- Redundant equations
- Missing variable
- Accidental double constraint

---

### 2. Solver Oscillation

Often caused by:

- Poor initial guesses
- Strongly nonlinear temperature dependence
- Reaction extent instability

---

### 3. Physically Impossible States

Examples:

- Negative molar flow
- Mole fractions outside [0, 1]
- Extreme temperatures

These usually indicate structural error rather than numerical instability.

---

## Best Practices

- Start simple (no energy balance)
- Add complexity gradually
- Verify mass conservation first
- Then add energy
- Then add reactions

Debugging is easier when complexity is layered.
