# GitHub Wiki Sections for MathLab
--
 
Use these as page titles/sections for your GitHub Wiki. They mirror the README structure but are split into wiki-friendly pages.
 
## 1) Home
- Short project summary (what MathLab is, who it is for)
- Core value proposition: transparent, educational, explicit physics
- Quick links to key wiki pages
 
## 2) Installation & Setup
- MATLAB version expectations
- How to clone/open the project
- Required folder/package conventions (`+proc`, `+proc/+units`)
- Common setup pitfalls (path issues, renamed package folders)
 
## 3) Quick Start
- Run the GUI (`MathLabApp`)
- Run command-line example (`run_case_water`)
- Minimal first workflow: define species → streams → units → solve
 
## 4) GUI Guide
### 4.1 Species Tab
- Table schema (`Name`, `MW`)
- What **Apply Species** does and why it resets dependent data
 
### 4.2 Streams Tab
- Value table vs Known Flags table
- Best practices for feed streams vs internal guesses
 
### 4.3 Units & Flowsheet Tab
- Adding/removing/configuring units
- Diagram legend (unit nodes, stream nodes, arrows)
 
### 4.4 Solve Tab
- Max iterations, tolerance
- DOF indicator meaning (green/amber/red)
- Convergence plot interpretation
- Solver log usage
 
### 4.5 Results Tab
- What solved stream outputs are shown
 
### 4.6 Sensitivity Tab
- Sweep setup workflow
- Reading failed points/gaps in the plotted response
 
## 5) Unit Operations Reference
- Material/path units: `Link`, `Mixer`, `Splitter`, `Separator`, `Purge`, `Recycle`, `Bypass`, `Manifold`, `Reactor`
- Spec/control blocks: `Source`, `Sink`, `DesignSpec`, `Adjust`, `Calculator`, `Constraint`
- Suggested per-unit subpage template:
- Purpose
- Inputs/outputs
- Parameters
- Governing equations (high-level)
- Typical use cases
- Common failure modes
 
## 6) Solver Concepts
- Known vs unknown variables
- Degrees of freedom and square systems
- LM solve strategy (high level)
- Variable parameterization notes (log flow, softmax composition)
 
## 7) Reactions & Reactor Modeling
- Reaction data model: reactants/products/stoich/conversion
- Worked stoichiometry example (`2H2 + O2 -> 2H2O`)
- Reactor variants:
- `StoichiometricReactor`
- `ConversionReactor`
- `YieldReactor`
- `EquilibriumReactor`
 
## 8) Custom Unit Development
- Creating `+proc/+units/YourUnit.m`
- Required methods (`equations`, `describe`, `streamNames`)
- Integrating custom units into GUI vs command-line only usage
 
## 9) Equation Independence Policy
- Why to prefer component balances
- Avoiding redundant constraints (component + total + normalization)
- Guidance on when to include/exclude `T` and `P` equations
 
## 10) Debugging & Diagnostics
- Enabling debug levels in code (`ProcessSolver.debugLevel`)
- `MATHLAB_DEBUG` environment variable behavior
- Interpreting top residual outputs
 
## 11) Troubleshooting
- FAQ-style table for common errors:
- mole fractions not summing to 1
- NaN/Inf residuals
- non-convergence
- non-square DOF
- missing streams in dialogs
 
## 12) Regression & Validation
- How to run `run_regression_suite`
- What the suite covers
- Recommended pre-merge validation expectations
 
## 13) Configuration Workflows
- `runFromConfig.m` usage
- Config round-trip behavior
- Suggested JSON/schema documentation page
 
## 14) Library Data (Thermo)
- `library/thermo` contents
- Shomate data source/format notes
- How thermo species are loaded and extended
 
## 15) Examples Cookbook
- Short pages per example in `examples/`
- Expected outcomes and what concept each example demonstrates
 
## 16) Contributing Guide
- Branching and commit hygiene
- Coding style expectations
- PR checklist (docs + regression considerations)
 
## Optional: Suggested Wiki Sidebar Order
1. Home
2. Installation & Setup
3. Quick Start
4. GUI Guide
5. Unit Operations Reference
6. Solver Concepts
7. Reactions & Reactor Modeling
8. Custom Unit Development
9. Equation Independence Policy
10. Debugging & Diagnostics
11. Troubleshooting
12. Regression & Validation
13. Configuration Workflows
14. Library Data (Thermo)
15. Examples Cookbook
16. Contributing Guide
