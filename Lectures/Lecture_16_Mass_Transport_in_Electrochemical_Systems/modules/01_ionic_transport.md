# 01 — Ionic transport and supporting electrolyte
Core, slides 2–9; source checked, final QA pending.

For isothermal dilute ideal independent-ion transport, with uniform standard chemical potential,
\[
\bar\mu_i=\mu_i^\circ+RT\ln a_i+z_iF\phi,\quad a_i=C_i/C^\circ.
\]
Electrical potential is energy per charge (V), while \(z_iF\phi\) is electrical energy per mole (J/mol). Positive ions migrate along E=-dφ/dx, negative ions oppositely. Molar flux:
\[
J_i=-\frac{C_i D_i}{RT}\frac{\partial\bar\mu_i}{\partial x}+C_iv
=-D_i\frac{\partial C_i}{\partial x}-\frac{z_iFD_iC_i}{RT}\frac{\partial\phi}{\partial x}+C_iv.
\]
All terms have units mol m^-2 s^-1. For stationary solution convection vanishes. For uncharged species the migration term vanishes, not diffusion.

A large excess of inert supporting ions increases bulk conductivity. Under the same field it increases supporting-ion current relative to active-ion migration current (slide 8); this comparison alone does not prove that active migration is negligible compared with active diffusion. Under suitable diffusion-limited electrode conditions, reduced bulk resistance yields small bulk field for bounded current, permitting the active-ion migration contribution to be neglected. Bulk ohmic drop is IR_s (slide 9); it does not necessarily decrease if I is increased sufficiently. Fixed bulk voltage is not fixed current. Supporting ions need not react at electrode. The slide's salt example is illustrative, not a validated experimental recipe. Bulk approximation does not imply zero interfacial double-layer field.
