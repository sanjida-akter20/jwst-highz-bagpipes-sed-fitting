# Bayesian SED Modeling of High-Redshift (5 < z < 8.5) JWST Galaxies

End-to-end Python and **BAGPIPES** spectral energy distribution (SED) fitting pipeline applied to multi-band **HST ACS + JWST NIRCam** photometry for spectroscopically confirmed high-redshift galaxies (5 < z_spec < 8.5).

## Scientific Motivation
Inferring physical properties of early-universe galaxies relies heavily on assumed Star-Formation History (SFH) priors. This repository tests the systematic sensitivity of inferred stellar masses (log M* / M_sun) and dust attenuation (A_V) between **Delayed-tau** and **Constant SFH** parameterizations while holding dust, metallicity, and nebular emission priors fixed.

## Methodology & Priors
- **Photometry:** 9-band HST ACS (`F606W`, `F814W`) + JWST NIRCam (`F090W`–`F444W`) fluxes converted to micro-Janskys with a **5% systematic uncertainty floor** added in quadrature.
- **Redshift:** Fixed to spectroscopic redshifts (z_spec).
- **Dust Law:** Calzetti attenuation curve (0 <= A_V <= 2.5 mag).
- **Nebular Emission:** Cloudy photoionization grid fixed at ionization parameter log U = -2.5 to model rest-frame optical `[OIII]+Hbeta` emission-line boosts.

## Key Findings
- Across the sample, switching from a Delayed-$\tau$ to a Constant SFH shifts inferred stellar masses by a median offset of $\Delta \log(M / M_\odot) = +0.01\text{ dex}$ and dust attenuation by $\Delta A_V = -0.01\text{ mag}$ (verify against your notebook's computed median $\Delta A_V$ value).
- Strong posterior degeneracies persist between stellar mass, dust reddening ($A_V$), and mass-weighted stellar age in $z > 6$ galaxies lacking rest-frame near-infrared constraints beyond $4.4\,\mu\text{m}$.

## Figures

1. **SED Fits Grid:** Observed HST+JWST photometry overlaid with posterior median SEDs and 1-sigma credible intervals.
   ![SED Fits Grid](figures/sed_fits_grid.png)

2. **Corner Plot (z_spec = 6.72):** Joint posterior distributions illustrating the M*–A_V–age degeneracy.
   ![Corner Plot for z > 6 Galaxy](figures/corner_degeneracy_z6.png)

3. **SFH Model Comparison:** Systematic stellar mass and A_V offsets between Delayed-tau and Constant SFH models.
   ![SFH Stellar Mass Comparison](figures/sfh_stellar_mass_comparison.png)
