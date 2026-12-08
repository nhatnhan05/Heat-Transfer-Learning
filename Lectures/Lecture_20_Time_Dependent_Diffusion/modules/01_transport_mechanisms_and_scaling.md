# M01 — Transport mechanisms and scaling

**Source-checked:** lecture slides 2–6; textbook Chapter 20, Table 20.0-1 and Example 20.1-1 (pp. 613–616). Original explanatory notes, not a transcription. Status: source_checked; final cross-module QA pending.

## Subproblem and purpose
Central problem: predict evaporation of liquid A into initially A-free gas B. Before computing a rate, identify how material is transported and the length/time scales that control the concentration field.

Given a fixed planar interface at z=0, gas occupies z>0. Assume ideal binary gas, constant T and P, constant total molar density c=P/(RT), constant D_AB, no reaction, one-dimensional transport, B insoluble in A, and interfacial equilibrium. The textbook specifies a maintained liquid level; a fixed interface is not automatic for a freely receding liquid surface. The initial gas contains B only. For pure liquid A at equilibrium, x_A0=p_A^sat(T)/P (textbook p. 614; not explicitly stated on slide 6). Assume 0<x_A0<1.

## 1. Eulerian versus Lagrangian (slides 2–3)
Eulerian: observe at a fixed coordinate. Lagrangian: follow a moving fluid element. With velocity v in one dimension, its material derivative is
$$\frac{Df}{Dt}=\frac{\partial f}{\partial t}+v\frac{\partial f}{\partial z}.$$
In a steady flow through a narrowing passage, the velocity at a given point is time independent but the element can accelerate while moving to faster regions. In the evaporation problem, use the molar-average frame for the species convection term.
**Source correction:** slide 3 writes a spatial velocity derivative equal to zero beside Eulerian view. For the steady-flow example, the condition is the partial time derivative equal to zero; spatial gradients need not vanish.

## 2. Transport fluxes (slides 4–5)
Convection carries a quantity with the bulk flow: volumetric density times velocity. Molecular transport acts through gradients.
| Transport | Convective flux | Molecular flux | Units |
|---|---|---|---|
| Heat (constant Cp, sensible enthalpy relative to a reference) | rho Cp (T-Tref) v | -k grad T | W/m² |
| Species A (molar basis) | C_A v* | -c D_AB grad x_A | mol/(m² s) |

Here C_A=c x_A; v* is molar-average velocity. At constant c, molecular molar flux is also -D_AB grad C_A. Convection is not restricted to externally forced flow: evaporation can induce mixture motion (M02). Do not set v*=0 just because no fan is present.

## 3. Relative importance of transport (slide 4)
Scale the convective and diffusion terms as U ΔC/L and D_AB ΔC/L². Their ratio is
$$Pe_m=\frac{UL}{D_{AB}}=Re\,Sc,\quad Re=\frac{UL}{\nu},\quad Sc=\frac{\nu}{D_{AB}}.$$
Similarly for heat (supplementary analogy), Pe_h=UL/alpha=Re Pr with Pr=nu/alpha. All are dimensionless; nu, D_AB and alpha have units m²/s. The dimensionless fields for mass transport without reaction and heat without viscous dissipation depend on dimensionless coordinates, time, Re and Sc or Pr, **for specified geometry, initial and boundary conditions**. Slide 4 gives this parameterization, not a universal claim that these numbers alone specify all problems.

## 4. Pure unsteady diffusion and penetration depth (slides 5–6)
For pure conduction, constant properties and no source or bulk motion:
$$\rho C_p\frac{\partial T}{\partial t}=k\nabla^2 T,\qquad \alpha=\frac{k}{\rho C_p}.$$
For a semi-infinite solid initially T0 with its surface held at T1 for t>0, the far field remains T0. The diffusion equation implies
$$\frac{\Delta T}{t}\sim\alpha\frac{\Delta T}{\delta_T^2}\quad\Rightarrow\quad\delta_T\sim\sqrt{\alpha t}.$$
The analogous pure mass diffusion equation is
$$\frac{\partial C_A}{\partial t}=D_{AB}\nabla^2 C_A,\qquad \delta_c\sim\sqrt{D_{AB}t}.$$
Use this form with constant D, no reaction and zero relevant convective velocity (or a justified dilute approximation). Table 20.0-1 distinguishes the constant-density mass-frame case and constant-c equimolar molar-frame case. The evaporation model generally requires convection even though this pure diffusion equation is a useful starting comparison.

Interpretation: the penetration depth is a characteristic distance, not a sharp front. Slide 5 gives delta_T=4 sqrt(alpha t). This is a conventional threshold for the pure diffusion step solution (supplementary explanation: at that distance erfc(2)≈0.00468); the scaling relation does not determine the numerical coefficient. For fixed interfacial composition and a similar-shaped profile, the characteristic surface gradient scales as Δx_A/delta_c. The exact coefficient may depend on x_A0 and Stefan flow; do not assume the pure-diffusion profile for the Arnold problem.

Characteristic diffusion spreading speed is delta_c/t ~ sqrt(D_AB/t), not individual molecular speed. The time required for diffusion over L scales as L²/D_AB.

## 5. Worked example (original)
At D_AB=1e-5 m²/s, compare characteristic diffusion lengths at t=1 s and t=25 s. They are approximately 3.16 mm and 15.8 mm using delta=sqrt(Dt) as the chosen scale. For fixed interfacial concentration and self-similar profiles, the gradient magnitude at 25 s is one fifth of that at 1 s. These are scaling estimates; do not use them as exact evaporation fluxes.

## Checkpoint questions (original)
1. A steady flow accelerates through a contracting tube. What is the distinction between the two descriptions of the fluid motion?
2. In the same evaporation model, time changes from 4 s to 64 s. How do the characteristic penetration depth and surface concentration gradient magnitude change?
3. At U=0.02 m/s, L=0.01 m and D_AB=2e-5 m²/s, compare the two transport terms.

### Answer key
1. At a fixed position the velocity is independent of time; a moving element can accelerate due to the spatial velocity gradient.
2. Depth increases by a factor of four and gradient magnitude decreases by four, for fixed interfacial composition and self-similar profiles.
3. Pe_m=10; convective term has a tenfold characteristic scale relative to diffusion. This is a scale estimate, not proof of local dominance everywhere.

## Result and next dependency
We know the physical assumptions, transport laws and characteristic length scale. We still do not know the mixture velocity or the exact surface gradient. M02 derives the relation between the surface flux, Stefan flow and concentration gradient.

## QA and source coverage
Slides 2–3: frames and material derivative, noted correction. Slide 4: ratio and dimensionless parameters. Slide 5: flux, pure heat equation, initial/boundary conditions and penetration depth. Slide 6: pure diffusion equation and physical assumptions; textbook p. 614 adds interfacial equilibrium relation. Scaling derivation, threshold interpretation and numerical exercises are original supplemental explanations. Dimensional checks: Pe dimensionless, sqrt(Dt) has length units, sqrt(D/t) velocity units. Textbook problems 20A.1 and 20A.3 primarily exercise the final evaporation model; dedicated short scaling and frame questions are added to address gaps. No individual learner assessment recorded.
