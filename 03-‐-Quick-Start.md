This page walks through a minimal setup to get a simple flowsheet running.

The goal here is not completeness — just enough to verify that everything works.

---

## Step 1 — Add Species

Open the **Species** tab and define at least one species.

For each species, enter:

- Name
- Molar mass (kg/kmol)
- Heat capacity coefficients
- Reference enthalpy

Make sure all species use the same reference temperature (default: 298.15 K).

---

## Step 2 — Create Streams

Go to the **Streams** tab.

Create a stream and specify:

- Temperature
- Pressure
- Total molar flow
- Composition

Verify:

$$
\sum_i y_i = 1
$$

If composition does not sum to 1, the solver may still run, but results will not be meaningful.

---

## Step 3 — Add a Unit Operation

Go to the **Unit Operations** tab.

For a first test, use:

- A simple Mixer (2 inlets → 1 outlet), or
- A Heater (1 inlet → 1 outlet)

Assign the streams accordingly.

Choose an operating mode. For example:

- Heater with fixed outlet temperature
- Mixer (adiabatic)

---

## Step 4 — Check Degrees of Freedom

Before solving, confirm:

- Every unknown has an equation
- No variable is accidentally fixed twice

At steady state:

$$
N_{\text{variables}} = N_{\text{independent equations}}
$$

If unsure, start with a very simple case.

---

## Step 5 — Run the Solver

Go to the **Run** tab.

Set:

- Residual tolerance
- Maximum iterations

Click **Run**.

If convergence succeeds:

- Check residual norm
- Inspect outlet stream values
- Verify mass and energy conservation

---

## If It Fails

Do not immediately change solver settings.

Instead:

- Simplify the flowsheet
- Remove energy balances
- Check structural consistency
- Confirm species data is correct

Start small. Build complexity gradually.
