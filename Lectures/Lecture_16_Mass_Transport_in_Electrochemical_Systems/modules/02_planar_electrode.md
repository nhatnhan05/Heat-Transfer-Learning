# 02 — Planar electrode, transient diffusion and current
Core, slides 10–12; source checked, final QA pending.

System: active reactant O initially uniform at C*, planar surface x=0, solution x>0, reduction O+n e^- -> R. Assume excess supporting electrolyte, stationary fluid, constant D, no bulk reaction, rapid electron transfer, semi-infinite domain and one-dimensional transport. Balance gives C_t=-J_x=D C_xx. IC C(x,0)=C* (x>0); BC C(0,t)=0 and C(infinity,t)=C* (t>0).

The lecture supplies \(C=C^*\operatorname{erf}(x/(2\sqrt{Dt}))\). Supplemental derivation: set u=x/(2sqrt(Dt)), f=C/C*. Then f''+2u f'=0, f'=B exp(-u²). Integrate f(u)=B integral_0^u exp(-s²) ds using f(0)=0; f(infinity)=1 gives B=2/sqrt(pi). This yields the lecture profile.

Differentiating with x gives \(C_x=C^*/\sqrt{\pi Dt}\exp(-x^2/(4Dt))\). At the surface:
\[
J(0,t)=-C^*\sqrt{D/(\pi t)},\qquad |i_d|=nFA|J(0,t)|=\frac{nFAC^*\sqrt D}{\sqrt{\pi t}}.
\]
Negative flux indicates transport toward the electrode, against +x. A|J| is mol/s of reactant; multiplying by nF gives C/s. Diffusion layer scales as sqrt(Dt). Higher D increases layer thickness and reduces gradient while increasing net flux as sqrt(D); time increases thickness and reduces current as t^-1/2.

Supplementary: Cottrell divergence as t approaches zero arises from ideal instantaneous surface depletion; finite electron-transfer kinetics, ohmic drop and double-layer charging matter at early times. Plot current magnitude against 1/sqrt(t) only in the diffusion-controlled interval to estimate D from slope. No universal initial current or fixed-current requirement.
