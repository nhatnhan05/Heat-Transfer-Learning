# M04–M06 — Solve the concentration field and return to the evaporation rate
Source: slides 9–15; textbook Example 20.1-1, pp. 614–616, Eqs.20.1-9 to 22. Original explanations; source checked.

## M04 — Similarity transformation
Goal: reduce two independent variables to one. With D=D_AB, fixed x_A0, and no imposed finite length or time, the diffusion scale is sqrt(Dt). Seek a self-similar solution:
$$Z=z/\sqrt{4Dt},\quad X=x_A/x_{A0},\quad x_A=x_{A0}X(Z).$$
Same Z means same normalized mole fraction in this solution. Chain rule:
$$Z_z=(4Dt)^{-1/2},\quad Z_t=-Z/(2t),\quad x_{A,z}=x_{A0}X'/\sqrt{4Dt},\quad x_{A,t}=-x_{A0}ZX'/(2t),\quad x_{A,zz}=x_{A0}X''/(4Dt).$$
Insert these in M03 PDE and divide by x_A0/(4t):
$$X''+\left[2Z+\frac{x_{A0}}{1-x_{A0}}X'(0)\right]X'=0.$$
Correct the minus sign printed on slide 9 before the surface derivative. Set
$$\varphi=-\tfrac12\frac{x_{A0}}{1-x_{A0}}X'(0),\quad X''+2(Z-\varphi)X'=0.$$
This agrees with slide 10 and textbook Eq.20.1-9. X(0)=1, X(infinity)=0; the IC for z>0 maps to the latter. No explicit t or D remains.

## M05 — Analytical solution
Goal: obtain the concentration profile and close the unknown parameter phi. Let Y=X'. Separate variables: dY/Y=-2(Z-phi)dZ; integrate ln|Y| (not ln Y, since slope is negative). Hence Y=C1 exp[-(Z-phi)^2]. Integrate again:
$$X=1+C_1\int_0^Z e^{-(u-\varphi)^2}du,\quad C_1=-1/\int_0^\infty e^{-(u-\varphi)^2}du.$$
$$\operatorname{erf}(a)=\frac{2}{\sqrt\pi}\int_0^a e^{-w^2}dw.$$
Substitute w=u-phi: limits -phi and Z-phi. Since erf is odd and erf(infinity)=1, the integral in numerator is sqrt(pi)/2 [erf(Z-phi)+erf(phi)], denominator sqrt(pi)/2 [1+erf(phi)]. Slide 13 has an inconsistent intermediate sign; use the definite integral identity.
$$X=\frac{1-\operatorname{erf}(Z-\varphi)}{1+\operatorname{erf}(\varphi)}.$$
Check X(0)=1, X(infinity)=0, X'<0.
**Textbook extension beyond slides:** derivative at the interface gives
$$X'(0)=-\frac{2e^{-\varphi^2}}{\sqrt\pi[1+\operatorname{erf}(\varphi)]},\quad
\varphi=\frac{x_{A0}}{1-x_{A0}}\frac{e^{-\varphi^2}}{\sqrt\pi[1+\operatorname{erf}(\varphi)]}.$$
Solve the scalar equation numerically or use Table 20.1-1. Phi is not a free input. For small x_A0, phi~x_A0/sqrt(pi); neglecting Stefan flow gives X~erfc(Z). As volatility rises, ignoring convection becomes less accurate (textbook pp.615–616).

## M06 — Final engineering results
M02 surface velocity and the definition of phi give
$$v_z^*=\varphi\sqrt{D/t},\quad N_{A,0}=cv_z^*,\quad \dot V_A=S\varphi\sqrt{D/t}.$$
Phi is dimensionless velocity scaled by sqrt(D/t), not the speed of individual molecules. Integrating (textbook Eq.20.1-20, beyond slide 15):
$$V_A(t)=2S\varphi\sqrt{Dt},\quad n_A=cV_A,\quad m_A=M_AcV_A.$$
V_A is vapor-equivalent volume at gas T,P, not liquid volume lost. Amount between times is V(t2)-V(t1). Rate decreases as t^-1/2 while amount grows as t^1/2. Rate diverges as t->0 in the ideal step model, but accumulated volume tends to zero. Finite tube, changing interface or temperature, and forced flow can invalidate model.

## Original worked example (one running problem)
For x_A0=0.25, D=1e-5 m²/s, S=0.01 m², t=100 s: phi≈0.1562 (solve closure), v≈4.94e-5 m/s, rate≈0.494 cm³/s, cumulative volume≈98.8 cm³. At t=400 s rate halves and cumulative volume doubles. Given T,P convert to moles via c=P/(RT).

## Textbook practice
20A.1 (p.648): infer D from the slope a of measured vapor-volume increment vs sqrt(t); use a=2S phi sqrt(D). Allow nonzero intercept because measurement starts after evaporation begins. Linear fit to the provided data gives a≈0.02669 cm³/s^0.5; x_A0≈0.05452, phi≈0.03139, S≈0.8544 cm², D≈0.248 cm²/s. Check data in textbook, not reproduced here.
20A.3 (p.648): use x_A0=p_sat/P, solve phi, compute m_A=M_A(P/RT)2S phi sqrt(Dt) separately at each pressure; D depends on pressure (approximately inverse P for a dilute gas at fixed T, supplementary). Absolute value requires D or a justified estimate. Not solved numerically here because no verified diffusivity input. Textbook provides part (a) answer.
Optional 20B.1 and 20B.2 extend the model beyond the lecture.

## Checkpoint (original)
(a) Derive X' and close phi. (b) At fixed x_A0, if D quadruples and time increases by factor 9, what happens to rate and amount? (c) Why is pure diffusion inadequate at higher x_A0?
Answers: (a) above. (b) rate 2/3, amount 6 times. (c) mixture motion driven by evaporation adds convective flux.
