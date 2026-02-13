MathLab is flexible, but structure matters.  
This page outlines recommended setup sequences.

---

## Standard Workflow

### Step 1 — Add Species

Define:

- Name
- Molar mass
- Cp coefficients
- Reference enthalpy

All species must share the same reference temperature.

---

### Step 2 — Define Streams

For each stream, specify:

- Temperature
- Pressure
- Total molar flow
- Composition

Ensure mole fractions satisfy:

$$
\sum_i y_i = 1
$$

---

### Step 3 — Add Unit Operations

For each unit:

- Select type
- Assign inlet streams
- Assign outlet streams
- Choose operating mode

Examples:

- Mixer (adiabatic)
- Heater (given $Q$)
- Reactor (adiabatic extent-based)

---

### Step 4 — Verify Degrees of Freedom

Before solving:

$$
N_{\text{variables}} = N_{\text{equations}}
$$

Do not rely on solver failure to detect structural errors.

---

### Step 5 — Run Solver

Set:

- Maximum iterations
- Residual tolerance

Inspect ranked residual output after solve.

---

## Incremental Modeling Strategy

When building complex flowsheets:

1. Disable reactions
2. Solve mass only
3. Add energy balances
4. Enable reactions
5. Refine operating specifications

Complexity should be layered.

---

## Recommended Development Mode

When developing new units:

- Test unit in isolation
- Connect to simple source/sink
- Validate conservation laws
- Only then integrate into large flowsheet

---

Structure first. Physics second. Solver last.
