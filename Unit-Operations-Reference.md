# Unit Operations Reference

Each unit operation is responsible for:

1. Declaring required variables  
2. Contributing independent equations  
3. Returning residuals  

Units do not solve themselves.

---

## Mixer

### Purpose

Combines multiple inlet streams into a single outlet stream.

### Equations

For each species j:

   $ sum(ṅ_in,j) - ṅ_out,j = 0 $

Energy balance:

   $ sum(ṅ_in * h_in) - ṅ_out * h_out = 0 $

### Assumptions

- No pressure drop  
- Adiabatic by default  
- Ideal mixing  

---

## Separator

### Purpose

Splits one inlet stream into two outlet streams.

### Variables

- Split fractions $ (φ_j) $

### Equations

For each species:

   $ ṅ_out1,j = φ_j * ṅ_in,j $
   $ ṅ_out2,j = (1 - φ_j) * ṅ_in,j $

Total flow is enforced through species balances.

---

## Heater / Cooler

### Purpose

Adds or removes heat from a stream.

### Operating Modes

- Given heat duty (Q)  
- Given outlet temperature  
- Adiabatic  

### Energy Equation

   $ ṅ_in * h_in + Q - ṅ_out * h_out = 0 $

Species flows remain unchanged:

   $ ṅ_in,j = ṅ_out,j $

---

## Reactor (Extent-Based)

### Purpose

Models reaction using stoichiometric coefficients.

### Equation Form

   $ ṅ_out,i = ṅ_in,i + ν_i * ξ $

Where:

- ν_i = stoichiometric coefficient  
- ξ = reaction extent  

Energy balance (adiabatic default):

   $ sum(ṅ_in * h_in) - sum(ṅ_out * h_out) = 0 $

---

## Unit Design Requirements

All units must:

- Contribute only independent equations  
- Avoid redundant balances  
- Clearly define operating mode  
- Match equations to variables  

No hidden constraints are allowed.
