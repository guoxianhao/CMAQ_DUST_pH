# CMAQ_DUST_pH
CMAQ source files for a study of windblown dust and aerosol pH

# CMAQ modifications for dust and aerosol pH

This repository contains three modified CMAQ files used in our study of windblown dust and aerosol pH.

- 'mech_cb6r3_ae7_aq.def' adds a reaction definition for heterogeneous sulfate formation.
- 'AEROSOL_CHEMISTRY.F' implements the corresponding reaction rate calculation.
- 'DUST_EMIS.F' multiplies the soil moisture from the Noah land surface model by 0.1 in the windblown dust emission calculation.

The sulfate reaction definition and rate calculation were adapted from [Tian et al. (2026)](https://doi.org/10.1016/j.jes.2026.03.029).
