This page covers how to get MathLab running locally and what you need before you start.

---

## Requirements

- MATLAB R2022a or newer (earlier versions may work, but are not tested)
- Optimization Toolbox (required for `fsolve`)
- No external libraries or toolboxes beyond standard MATLAB + Optimization Toolbox

MathLab currently runs entirely inside MATLAB. There are no external runtime dependencies.

---

## Clone the Repository

From a terminal:

    git clone https://github.com/<your-username>/mathlab.git

Or download the repository as a ZIP and extract it.

---

## Add to MATLAB Path

Open MATLAB and run:

```matlab
addpath(genpath('path_to_mathlab'))
savepath
```

Make sure the path does not conflict with other projects that define similarly named functions.

---

## Verify Installation

From the root directory, run:

```matlab
run MathLabApp.m
```

If everything is configured correctly:

- The GUI should launch
- No missing function errors should appear
- A simple example flowsheet should solve

If `fsolve` is not available, MATLAB will report a missing function. That indicates the Optimization Toolbox is not installed.

---

## Folder Structure Overview

Typical layout:

    /core
        /solver
        /thermodynamics
        /units
        /streams
    /gui
    /examples
    /tests
    MathLabApp.m

- `core/` contains the computational engine.
- `gui/` contains interface code.
- `examples/` contains small demonstration cases.
- `tests/` contains regression and validation tests.

You generally should not need to modify anything in `core/` unless developing new features.

---

## Recommended Development Setup

If you plan to modify MathLab:

- Keep the repository under version control.
- Create a branch before making structural changes.
- Run regression tests before merging changes.
- Avoid editing thermodynamic core logic casually — small changes can propagate widely.

---

MathLab is lightweight to install, but strict in structure.  
If it fails to run, the issue is almost always path-related.
