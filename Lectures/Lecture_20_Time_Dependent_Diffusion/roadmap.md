# Lecture 20 — Time-dependent diffusion (pilot roadmap)

## Central problem
A liquid A evaporates into an initially A-free, semi-infinite gas B. Determine the gas-phase concentration distribution and instantaneous evaporation rate. The accumulated amount is a supplemental application.

Given: binary diffusion coefficient, interfacial composition, surface area, constant gas temperature and pressure. Model: one-dimensional, ideal binary gas, constant total molar concentration, fixed interface, B cannot cross the interface, no reaction, constant diffusivity.

## Roadmap
| ID | Subproblem | Source locator (lecture slides) | Result needed | Next dependency |
|---|---|---|---|---|
| M01 | Identify transport mechanisms and scales | 2–6 | characteristic penetration depth; distinguish convection and diffusion | physical system |
| M02 | Relate evaporation to gas flow and surface gradient | 6–8 | surface flux and molar-average velocity | unknown surface gradient |
| M03 | Formulate transport model | 7–8 | governing PDE, IC and BCs | solve concentration field |
| M04 | Reduce the PDE | 9–10 | similarity coordinate and normalized ODE | analytical solution |
| M05 | Solve normalized concentration distribution | 11–14 | error-function profile and parameter closure | evaluate interfacial flux |
| M06 | Return to engineering target | 14–15 | instantaneous rate; integrated amount (supplemental) | transfer problem |

## Verification priorities
- Distinguish constant total concentration from zero mixture velocity.
- Distinguish zero B flux at the interface from zero B flux everywhere.
- Derive the ODE from the conservation equation; check the surface-gradient sign rather than copying handwritten notation.
- Apply boundary conditions and verify error-function normalization.
- Separate instantaneous rate from cumulative volume. Verify units and limiting behavior.

Source locators are based on the existing teaching session. Reopen the exact lecture slides before marking modules source-checked; textbook exercise inventory remains incomplete. No source PDFs are hosted here.
