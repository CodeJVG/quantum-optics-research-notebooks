# Quantum-enabled operation of a microwave-optical interface

## Reference

R. Sahu, W. Hease, A. Rueda, G. Arnold, L. Qiu, and J. M. Fink,
*Quantum-enabled operation of a microwave-optical interface*,
Nature Communications **13**, 1276 (2022).

[Original publication](https://doi.org/10.1038/s41467-022-28924-2)

## Overview

This project presents a theoretical and computational study of cavity 
electro-optic transduction, focusing on coherent microwave–optical conversion 
and the noise mechanisms that limit its performance.

Particular attention is given to the transient dynamics of pulsed conversion, 
the suppression of the unwanted Stokes interaction, and the conditions required 
for low-noise operation.

## Theoretical Framework

The physical system is described using a multimode electro-optic Hamiltonian, 
quantum Langevin equations, and input–output theory.

The theoretical developments include:

- Beam-splitter and two-mode squeezing interactions.
- Suppression of the Stokes process through optical mode hybridization.
- Coherent intracavity dynamics.
- Frequency-dependent scattering matrix.
- Steady-state transduction efficiencies.
- Thermal and quantum noise spectra.
- Input-referred added noise.

The mathematical developments and physical interpretations are presented in 
the accompanying [lecture notes](Notes.pdf).

## Computational Analysis

### High-Cooperativity Pulsed Conversion

[High-cooperativity.ipynb](High-cooperativity.ipynb)

The coherent dynamics are obtained by numerical integration of the 
time-dependent equations of motion under the undepleted-pump approximation.

The analysis includes:

- Bidirectional conversion under continuous-wave and pulsed signal excitation.
- Conversion of phase-modulated signals.
- Transient dynamics near unity cooperativity.
- Comparison between peak and steady-state transduction efficiencies.
- Influence of residual Stokes amplification.

### Thermal and Quantum Noise

[Noise.ipynb](Noise.ipynb)

The noise properties are evaluated through a frequency-dependent scattering 
matrix and the corresponding input correlation matrix.

The analysis includes:

- Spectral decomposition of thermal and quantum noise contributions.
- Integration over a finite-bandwidth Gaussian measurement filter.
- Reproduction of the theoretical output noise maps in Figures 3d–e.
- Evaluation of input-referred added noise, corresponding to Figures 4b–c.

The numerical analysis considers the cold microwave waveguide approximation 
and vacuum optical reservoirs. Experimental data markers are not included.

## Project Materials

| File | Description |
| --- | --- |
| [Notes.pdf](Notes.pdf) | Theoretical lecture notes. |
| [High-cooperativity.ipynb](High-cooperativity.ipynb) | Coherent time-domain simulations. |
| [Noise.ipynb](Noise.ipynb) | Thermal and quantum noise analysis. |
| [Scattering-matrix.nb](Scattering-matrix.nb) | Symbolic derivation of the scattering formalism. |
| [Scattering-matrix.pdf](Scattering-matrix.pdf) | PDF version of the symbolic calculations. |

## Dependencies

The computational notebooks require Python and the following libraries:

- NumPy
- SciPy
- Matplotlib

```bash
pip install numpy scipy matplotlib jupyter
```

Wolfram Mathematica is required only for the symbolic notebook. Its PDF 
version is provided for reference.