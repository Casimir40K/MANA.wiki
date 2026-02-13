The GUI is a configuration layer over the equation engine. It does not perform calculations itself.

Its purpose is to:

- Define species
- Define streams
- Configure unit operations
- Launch the solver
- Display diagnostics

---

## Species Tab

Used to define thermodynamic properties.

Each row represents one species.

Required inputs:

- Name
- Molar mass
- Cp coefficients
- Reference enthalpy

All species must use a consistent reference state.

Changing species data after building a flowsheet may invalidate energy balances.

---

## Streams Tab

Each stream stores:

- Temperature
- Pressure
- Total molar flow
- Composition

Streams are containers only. They do not compute balances.

Be careful when editing composition values — ensure normalization.

---

## Unit Operations Tab

This is where structure is defined.

For each unit:

- Select type (Mixer, Heater, Reactor, etc.)
- Assign inlet streams
- Assign outlet streams
- Choose operating mode

Operating mode determines which variables are fixed and which are solved.

This is where most structural mistakes happen.

---

## Run Tab

Controls solver execution.

Settings typically include:

- Maximum iterations
- Residual tolerance

After running, residual ranking is displayed.

Large residuals indicate imbalance in specific equations.

---

## Logs / Diagnostics

The log output shows:

- Convergence status
- Largest residual components
- Unit and equation indices

Use this to trace structural issues.

---

## General Advice

- Do not edit multiple structural elements at once.
- After changing unit connections, re-check degrees of freedom.
- If the solver fails, inspect the largest residual first.

The GUI is a structural interface — not a physics engine.
