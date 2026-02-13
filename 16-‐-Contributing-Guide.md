MathLab is structured around strict equation discipline. Contributions are welcome, but structural consistency is critical.

---

## Before Contributing

Please ensure:

- You understand how residual equations are assembled.
- You understand equation independence requirements.
- You have run existing regression tests.

MathLab is sensitive to structural changes.

---

## Development Principles

When adding new features:

1. Do not introduce hidden equations.
2. Do not modify thermodynamic reference states casually.
3. Do not silently fix variables.
4. Document degrees of freedom clearly.

Every added equation must be defensible.

---

## Adding a New Unit

Before submitting:

- Count unknowns.
- Count independent equations.
- Verify:

$$
N_{\text{unknowns}} = N_{\text{equations}}
$$

- Test mass conservation.
- Test energy conservation.
- Run regression cases.

Include at least one example demonstrating usage.

---

## Modifying Thermodynamics

Thermodynamics is centralized for a reason.

If modifying:

- Confirm enthalpy integrals remain consistent.
- Confirm all species use the same reference temperature.
- Run all energy-based regression tests.

Small changes here affect every unit.

---

## Coding Style

- Keep functions focused.
- Avoid global state.
- Comment equations clearly.
- Avoid unnecessary abstraction.

This project values clarity over cleverness.

---

## Pull Requests

A good pull request should:

- Clearly describe the structural change.
- Explain why it is necessary.
- Confirm regression tests pass.
- Mention any known limitations.

If unsure whether a change violates equation independence, open a discussion before implementing.

---

MathLab prioritizes physical correctness over convenience.

Please maintain that standard.
