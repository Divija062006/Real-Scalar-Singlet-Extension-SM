# Real Scalar Singlet Dark Matter

This repository contains the implementation and computational study of the **Real Scalar Singlet Extension of the Standard Model (RSSDM)**, in which a real scalar singlet is considered as a dark matter candidate.

## Overview

The model extends the Standard Model by introducing a real scalar singlet \(S\). A \(Z_2\) symmetry, under which \(S \rightarrow -S\), stabilises the scalar and makes it a dark matter candidate. The singlet is assumed to have no vacuum expectation value.

The interaction between the singlet scalar and the Standard Model Higgs field is described by a Higgs-portal coupling. The dark matter mass and Higgs-portal coupling are varied to study their effects on the thermal relic abundance.

The scalar potential of the model is given by

$$V(H,S) = -\mu_H^2 H^\dagger H + \lambda_H (H^\dagger H)^2 + \frac{1}{2}\mu_S^2 S^2 + \frac{\lambda_S}{4}S^4 + \frac{\lambda_{HS}}{2}H^\dagger H S^2.$$

Here, $H$ denotes the Standard Model Higgs doublet and $S$ is the real scalar singlet. The parameter $\lambda_{HS}$ controls the interaction between the Higgs field and the dark matter candidate.

## Tools and software

The project uses:

- **Mathematica** and **FeynRules** for implementing the model.
- **CalcHEP** for generating and checking the model implementation.
- **micrOMEGAs** for dark matter phenomenology, including relic-density calculations.
- **C** for numerical parameter scans.
- **Python** for processing and plotting numerical results.

## Methodology

1. Define the model particle content, parameters, symmetries and Lagrangian in FeynRules.
2. Export the model to CalcHEP format.
3. Check the generated model in CalcHEP.
4. Import the CalcHEP model into micrOMEGAs.
5. Calculate dark matter observables and perform parameter scans.
6. Analyse and visualise the numerical results using Python.

## Relic-density study

The observed dark matter relic abundance is approximately

$$
\Omega_{\rm DM}h^2 \simeq 0.12.
$$

This value serves as a reference for comparing the predicted thermal relic abundance with cosmological observations.

A numerical scan of the dark matter mass was performed over the range

$$
10\,\mathrm{GeV} \leq m_{\rm DM} \leq 1000\,\mathrm{GeV},
$$

for three Higgs-portal coupling values,

$$
\lambda_{HS} = 0.05,\quad 0.07,\quad 0.10.
$$

The relic-density values in this scan were calculated using micrOMEGAs. Python was used to process the output and generate the mass-versus-relic-density plot.

The scan includes the region near the Higgs resonance, $m_{\rm DM} \simeq m_h/2$, where Higgs-mediated annihilation can significantly affect the predicted relic abundance.

## Repository contents

The repository includes the FeynRules model, the generated CalcHEP model files, micrOMEGAs input and calculation files, and numerical results and/or plots associated with the study.

Refer to the individual files and directories for their specific contents.

## Notes

- FeynRules, CalcHEP and micrOMEGAs are external software packages and are not necessarily distributed with this repository. Install them separately and follow their respective documentation and licence conditions.
- The relic-density scan described above uses micrOMEGAs. The Python code used for plotting does not independently solve the Boltzmann equations.
- This repository records the current implementation and computational results. Further numerical checks and comparisons may be added as the study progresses.
