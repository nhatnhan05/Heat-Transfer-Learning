# Lecture 20 — Exam quick recall
Central problem: compute unsteady evaporation into initially pure B. Need surface flux -> surface gradient -> concentration PDE -> similarity solution -> rate. Given D, S, x_A0, T, P. Assumptions: ideal gas, fixed interface, 1D semi-infinite gas, constant c,D,T,P, no reaction, B impermeable.
- c=C_A+C_B constant does not imply no flow. N_B=0 only at interface in the unsteady model. N_A+N_B=cv*. Total balance gives partial_z v*=0.
- Molecular flux -cD grad x_A; total adds cx_A v*. Depth ~sqrt(Dt); surface gradient ~x_A0/depth for self-similar profiles; Pe=UL/D=Re Sc.
- v*=-D/(1-x_A0)(partial_z x_A)_0; N_A,0=cv*. PDE: partial_t x_A+v*partial_z x_A=D partial_zz x_A. IC x_A(z,0)=0 for z>0; BC x_A(0,t)=x_A0 and x_A(infinity,t)=0.
- Z=z/sqrt(4Dt), X=x_A/x_A0; Z_z=1/sqrt(4Dt), Z_t=-Z/(2t). X''+2(Z-phi)X'=0; phi=-0.5 x_A0/(1-x_A0) X'(0).
- X=erfc(Z-phi)/(1+erf(phi)); X(0)=1, X(infinity)=0. Integral of exp(-w²) from a to b = sqrt(pi)/2 times [erf(b)-erf(a)]. Lower bound after shift is -phi.
- Textbook closure: phi=x_A0/(1-x_A0) exp(-phi²)/[sqrt(pi)(1+erf(phi))]. Compute phi before numerical rate.
- v*=phi sqrt(D/t); rate S v*, amount 2S phi sqrt(Dt), moles c times vapor-equivalent volume. Rate decreases, amount increases; interval amount = difference.
Practice: 20A.1 and 20A.3 (textbook p.648); optional 20B.1 and 20B.2. See modules for worked method and caveats.
