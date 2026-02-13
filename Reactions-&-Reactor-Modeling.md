MathLab models reactions using an extent-based formulation. This ensures clean mass conservation and clear degrees-of-freedom control.

---

## Stoichiometric Representation

For a reaction:

$$
\sum_i \nu_i A_i = 0
$$

Where:

- $\nu_i$ = stoichiometric coefficient  
- Reactants: $\nu_i < 0$  
- Products: $\nu_i > 0$

---

## Extent of Reaction Formulation

Species molar flows are updated using:

$$
\dot{n}_{out,i} = \dot{n}_{in,i} + \nu_i \, \xi
$$

Where:

- $\xi$ = reaction extent

This guarantees exact atomic conservation.

---

## Multiple Reactions

For $R$ reactions:

$$
\dot{n}_{out,i} = \dot{n}_{in,i} + \sum_{r=1}^{R} \nu_{i,r} \xi_r
$$

Each reaction introduces one new variable: $\xi_r$.

---

## Energy Balance

Adiabatic reactor:

$$
\sum \dot{n}_{in} h_{in} = \sum \dot{n}_{out} h_{out}
$$

Non-adiabatic reactor:

$$
\sum \dot{n}_{in} h_{in} + Q = \sum \dot{n}_{out} h_{out}
$$

---

## Degrees of Freedom

For a single reaction:

- Unknowns: $\xi$, outlet temperature (if adiabatic)
- Equations: species balances + energy balance

Always verify:

$$
\text{Unknowns} = \text{Independent equations}
$$

---

## Future Extensions

Planned reactor types:

- Equilibrium reactor (Gibbs minimization)
- Conversion-based reactor
- Kinetic PFR
- Multi-reaction equilibrium systems

---

## Design Philosophy

Reactor equations should:

- Preserve elemental balance exactly
- Avoid redundant total mass balances
- Be fully independent

Reaction modeling should never rely on empirical “shortcuts” that violate conservation.
