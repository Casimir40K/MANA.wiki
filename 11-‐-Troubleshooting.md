When a flowsheet does not converge, the cause is usually structural — not numerical.

This page outlines systematic resolution steps.

---

## Problem: Solver Does Not Converge

### Likely Causes

- Over-specified system
- Under-specified system
- Poor initial guesses
- Strongly nonlinear temperature dependence
- Reaction extent instability

---

### First Action

Check:

$$
N_{\text{variables}} = N_{\text{independent equations}}
$$

If false, stop. Fix structure first.

---

## Problem: Singular Matrix

Usually caused by:

- Redundant total mass balance
- Duplicate energy constraint
- Fixing heat duty while also assuming adiabatic

Example mistake:

Adiabatic reactor + fixed $Q = 0$  
This adds two constraints for one variable.

---

## Problem: Energy Imbalance

Check:

- Reference temperature consistency
- Cp coefficient accuracy
- Unit system (kJ/kmol vs J/mol)

Verify enthalpy calculation:

$$
h(T) = h_{ref} + \int_{T_{ref}}^{T} C_p(T)\, dT
$$

---

## Problem: Negative Molar Flows

Indicates:

- Excessive reaction extent
- Poor initial guess
- Incorrect stoichiometric signs

Reactants must have negative $\nu_i$.

---

## Problem: Oscillating Temperature

Often caused by:

- Strong heat release
- Large Cp variation
- Poor scaling

Try:

- Better initial guess
- Fix temperature temporarily
- Solve composition first

---

## General Debug Strategy

1. Solve without energy balance
2. Add energy
3. Add reaction
4. Increase complexity gradually

Build upward. Do not debug everything at once.
