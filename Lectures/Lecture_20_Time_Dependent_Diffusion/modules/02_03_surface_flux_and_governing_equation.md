# M02–M03 — From evaporation to the governing PDE
Source: lecture slides 6–8; textbook Example 20.1-1, pp. 613–614. Original explanations; source checked.

## M02 — Surface flux and Stefan flow
Goal: find how much A crosses the interface. The fixed interface at z=0 supplies A to an initially A-free, semi-infinite ideal gas. Constant T,P gives constant c=P/(RT); C_A=c x_A, C_B=c(1-x_A). A decreases with z, B increases. The gas added by evaporation displaces the mixture upward; constant c does not imply zero flow.
$$J_A^*=-cD_{AB}\partial_z x_A,\quad N_A=J_A^*+cx_Av_z^*,\quad N_A+N_B=cv_z^*.$$
B diffuses down and convects up. At the fixed nonpermeable interface N_B(0,t)=0, but in unsteady bulk gas N_B need not be zero. In a fixed volume an increase of A is accompanied by an equal decrease of B. This does not require zero individual species accumulation.
Summing the species balances with no reaction:
$$\partial_t c=-\partial_z(cv_z^*)=0\Rightarrow \partial_z v_z^*=0.$$
Thus v_z^*(z,t)=v_z^*(0,t), not constant in time. At the interface N_A,0=cv_z^* and
$$N_{A,0}=-cD_{AB}(\partial_z x_A)_0+x_{A0}N_{A,0}.$$
$$N_{A,0}=-\frac{cD_{AB}}{1-x_{A0}}(\partial_z x_A)_0,\qquad v_z^*=-\frac{D_{AB}}{1-x_{A0}}(\partial_z x_A)_0.$$
The surface gradient is negative, hence flux and velocity are positive. The factor 1/(1-x_A0) arises because the evaporating species also moves with the mixture. Unknown: surface gradient. Scaling for fixed x_A0 and self-similar profiles gives |gradient|~x_A0/sqrt(Dt), rate and velocity proportional to t^(-1/2).

## M03 — Governing equation
Goal: determine the unknown concentration gradient by solving for x_A(z,t).
General binary mole-fraction equation from slide 7:
$$c(\partial_t x_A+\mathbf v^*\cdot\nabla x_A)=cD_{AB}\nabla^2x_A+x_B R_A-x_A R_B$$
for constant c,D. Alternatively, start from species balance $\partial_t C_A=-\partial_z N_A+R_A$. Insert the M02 flux, expand the product, drop R_A and the term $x_A\partial_z v_z^*$ under stated assumptions. Divide by c:
$$\partial_t x_A+v_z^*\partial_z x_A=D_{AB}\partial_{zz}x_A.$$
Substitute M02 velocity:
$$\partial_t x_A-\frac{D_{AB}}{1-x_{A0}}(\partial_z x_A)_0\partial_z x_A=D_{AB}\partial_{zz}x_A.$$
IC: x_A(z,0)=0 for z>0. BC: x_A(0,t)=x_A0 for t>0; x_A(infinity,t)=0. The surface composition is held fixed; at equilibrium for pure A, x_A0=p_A^sat/P (textbook p.614). No steady-state assumption. The ideal step at t=0 is discontinuous at the corner.
All PDE terms have units s^-1. Slide 7's expansion of minus divergence has a wrong sign on the grad-c term; correct expansion is minus v dot grad c minus c div v, with no effect here since c is constant. Slide 8 uses approximate equality for N_B,0; the maintained fixed, impermeable interface model sets it to zero (textbook Eq.20.1-3/4).

## Checkpoint (original)
1. Explain why c=constant does not force N_B=0 everywhere.
2. Derive the surface velocity and PDE from the balances without looking.
3. If A rises by 15 mol/m³ in a fixed volume with no reaction, what happens to B?
Answers: (1) total accumulation vanishes, but species accumulation can be nonzero; only interface B flux is zero. (2) equations above. (3) B decreases by 15 mol/m³; integrated B outflow exceeds inflow.
Next: solve the PDE for the missing gradient using similarity.
