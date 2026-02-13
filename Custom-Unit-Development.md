MathLab is designed to be extensible. New unit operations can be added by defining residual equations and registering variables properly.

---

## Core Rule

A unit must:

1. Declare its variables  
2. Contribute independent equations  
3. Return residual values only  

Units must never directly modify global state.

---

## Required Function Structure

A unit residual function should conceptually follow:

```
function R = unit_residual(x, streams, params)
```

Where:

- `x` = global variable vector
- `streams` = indexed stream data
- `params` = unit parameters
- `R` = vector of residuals

---

## Equation Design Requirements

Each equation must:

- Represent a physical law
- Be independent
- Introduce new information

Avoid:

- Redundant total mass balances
- Duplicate energy equations
- Hidden constraints

---

## Degree of Freedom Check

Before implementation, manually verify:

$$
N_{\text{unknowns}} = N_{\text{independent equations}}
$$

Failure to do this is the most common source of instability.

---

## Energy Handling

If the unit includes heat transfer:

$$
\sum \dot{n}_{in} h_{in} + Q = \sum \dot{n}_{out} h_{out}
$$

If adiabatic, omit $Q$ and do not fix it elsewhere.

---

## Best Development Practice

When creating a new unit:

1. Implement mass balances only  
2. Verify convergence  
3. Add energy balance  
4. Re-check independence  
5. Test against simple known case  

---

## Testing Requirements

Before merging a new unit:

- Verify mass conservation  
- Verify energy conservation  
- Run regression test  
- Confirm Jacobian is non-singular  

---

Custom units should follow the same structural rigor as built-in units.  
Stability depends on discipline.
