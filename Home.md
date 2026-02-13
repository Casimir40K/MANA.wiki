# MathLab

MathLab is an equation-based thermodynamic process simulation framework built in MATLAB. It is designed to be transparent, extensible, and physically rigorous.

Unlike traditional black-box simulators, MathLab exposes every equation that participates in solving a flowsheet. Unit operations contribute residual equations. Streams contain variables. A global nonlinear solver resolves the entire system simultaneously.

At its core, MathLab solves:

$$ F(x) = 0 $$

Where:

- `x` is the global variable vector  
- `F` is the global residual vector  

The solver does not “know” what a mixer or reactor is. It only sees equations.

---

## What MathLab Is Designed For

- Thermodynamic education  
- Research prototyping  
- Custom reactor modeling  
- Solver experimentation  
- Careful equation debugging  
- Degrees-of-freedom analysis  

It is intentionally strict about equation independence and system structure.

---

## Core Design Principles

### 1. Equation-Based Architecture

Every unit operation defines its own equations. Nothing is hidden or automatically added behind the scenes.

If a mass balance exists, it is written explicitly.  
If an energy balance exists, it is written explicitly.  

There are no silent closures.

---

### 2. Streams Are Variable Containers

Streams do not calculate anything.

They store:

- Temperature  
- Pressure  
- Total molar flow  
- Composition  

All balances are handled by unit operations.

---

### 3. Centralized Thermodynamics

Thermodynamic calculations are:

- Reference-state controlled (default: 298.15 K)  
- Based on kJ/kmol  
- Ideal gas (current baseline)  

This ensures consistency across all units and makes it easier to extend the framework later.

---

### 4. Degrees of Freedom Are Explicit

MathLab does not auto-fix over- or under-specified flowsheets.

Users are responsible for:

- Fixing appropriate variables  
- Choosing operating modes  
- Ensuring equation count matches variable count  

This makes the framework suitable for learning and research.

---

## Current Capabilities

- Arbitrary number of species  
- Arbitrary number of unit operations  
- Mixer  
- Separator  
- Heater / Cooler  
- Extent-based Reactor  
- Global nonlinear solving via `fsolve`  

---

MathLab is not intended to hide thermodynamics. It is intended to make it visible.
