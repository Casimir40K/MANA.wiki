This page provides small, structurally clean examples that illustrate common MathLab use cases.

---

## Example 1 — Two-Stream Mixer

**Given:**

- Two inlet streams
- Known temperatures and compositions
- Adiabatic mixing

**Solve For:**

- Outlet temperature
- Outlet composition

### Governing Equations

Species balances:

$$
\dot{n}_{out,j} = \dot{n}_{1,j} + \dot{n}_{2,j}
$$

Energy balance:

$$
\sum \dot{n}_{in} h_{in} = \dot{n}_{out} h_{out}
$$

---

## Example 2 — Heater with Fixed Outlet Temperature

**Given:**

- Inlet stream
- Target outlet temperature

**Solve For:**

- Heat duty $Q$

Energy balance:

$$
\dot{n}_{in} h_{in} + Q = \dot{n}_{out} h_{out}
$$

---

## Example 3 — Adiabatic Single Reaction

Reaction:

$$
A \rightarrow B
$$

Stoichiometry:

$$
\nu_A = -1, \quad \nu_B = +1
$$

Species update:

$$
\dot{n}_{out,A} = \dot{n}_{in,A} - \xi
$$

$$
\dot{n}_{out,B} = \dot{n}_{in,B} + \xi
$$

Energy balance determines outlet temperature.

---

## Example 4 — Separator with Split Fractions

Define split $\phi_j$ for each species:

$$
\dot{n}_{out1,j} = \phi_j \dot{n}_{in,j}
$$

$$
\dot{n}_{out2,j} = (1 - \phi_j)\dot{n}_{in,j}
$$

Ensure:

$$
0 \le \phi_j \le 1
$$

---

## Example Philosophy

Examples should:

- Be minimal
- Have known analytical expectations
- Clearly document unknowns
- Clearly document equations

They are structural demonstrations — not production cases.
