Thermodynamic consistency is centralized in MathLab. All units rely on a shared thermodynamic library.

---

## Current Model: Ideal Gas

The current implementation assumes:

- Ideal gas behavior
- Temperature-dependent heat capacity
- Reference state at 298.15 K
- Units: kJ/kmol

---

## Heat Capacity Model

Species heat capacity is defined as:

$$
C_p(T) = a + bT + cT^2 + dT^3
$$

Coefficients are stored per species.

---

## Enthalpy Calculation

Enthalpy relative to reference:

$$
h(T) = h_{ref} + \int_{T_{ref}}^{T} C_p(T)\, dT
$$

Expanded form:

$$
h(T) = h_{ref} + a(T-T_{ref})
+ \frac{b}{2}(T^2 - T_{ref}^2)
+ \frac{c}{3}(T^3 - T_{ref}^3)
+ \frac{d}{4}(T^4 - T_{ref}^4)
$$

---

## Species Data Structure

Each species stores:

- Name
- Molar mass (kg/kmol)
- Cp coefficients
- Reference enthalpy

---

## Reference State Policy

All species must share:

- Same $T_{ref}$
- Same energy basis

Mixing inconsistent reference states will cause artificial energy imbalance.

---

## Planned Extensions

Future thermodynamic models may include:

- NASA polynomial format
- Real gas EOS (Peng–Robinson)
- Activity coefficient models
- Entropy tracking

Thermodynamics must remain centralized to prevent unit-level drift.
