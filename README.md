# Relativistic Structure of White Dwarfs: A Theoretical and Observational Study

**Author:** Kalamata Chaitanya  
**Institution:** National Institute of Technology Rourkela  
**Research Area:** General Relativity | Astrophysics | Relativistic Stellar Structure

---

## 1. Abstract

White dwarfs are compact stellar remnants whose internal structure is governed primarily by electron degeneracy pressure. Their mass–radius relationship provides an important testing ground for understanding the transition from Newtonian to relativistic stellar structure.

This project investigates the structural properties of non-rotating white dwarfs through theoretical modelling and comparison with observational mass–radius measurements. Newtonian and relativistic polytropic equations of state are considered alongside the exact zero-temperature Fermi equation of state. The Tolman–Oppenheimer–Volkoff (TOV) equations are numerically integrated to obtain relativistic stellar configurations. The resulting theoretical mass–radius relationships are compared with observational data to examine the applicability and limitations of different stellar models.

## 2. Research Objectives

The primary objectives of this project are:

1. To investigate the mass–radius relationship of white dwarfs using Newtonian stellar structure equations.
2. To study relativistic corrections to stellar structure through the TOV equations.
3. To examine the applicability of the relativistic polytropic equation of state.
4. To investigate white dwarf structure using the exact zero-temperature Fermi equation of state.
5. To compare theoretical mass–radius predictions with observational measurements.
6. To examine the differences between approximate polytropic models and the exact Fermi equation of state.

## 3. Theoretical Framework

### 3.1 Newtonian Stellar Structure

For a spherically symmetric star in hydrostatic equilibrium, the Newtonian stellar structure equations are

\[
\frac{dM(r)}{dr}=4\pi r^2\rho(r),
\]

\[
\frac{dP(r)}{dr}
=-\frac{GM(r)\rho(r)}{r^2}.
\]

For a non-relativistic degenerate electron gas, the polytropic equation of state is

\[
P=K\rho^{5/3}.
\]

This corresponds to a polytropic index

\[
n=\frac{3}{2}.
\]

The Lane–Emden equation is employed to obtain the corresponding stellar density profiles and mass–radius relationship.

### 3.2 Relativistic Stellar Structure

In the relativistic regime, Newtonian hydrostatic equilibrium is replaced by the Tolman–Oppenheimer–Volkoff equations.

The TOV equations are

\[
\frac{dM(r)}{dr}
=4\pi r^2\frac{\varepsilon(r)}{c^2},
\]

and

\[
\frac{dP(r)}{dr}
=
-\frac{G}{c^2}
\frac{
(\varepsilon+P)
\left(M+\frac{4\pi r^3P}{c^2}\right)
}{
r^2\left(1-\frac{2GM}{rc^2}\right)
}.
\]

Here,

- \(M(r)\) is the enclosed gravitational mass.
- \(P(r)\) is the pressure.
- \(\varepsilon(r)\) is the total energy density.
- \(G\) is the gravitational constant.
- \(c\) is the speed of light.

The equations are numerically integrated with appropriate central conditions until the stellar surface is reached, where the pressure approaches zero.

### 3.3 Relativistic Polytropic Equation of State

The relativistic polytropic model is investigated using

\[
P=K\rho^{1+1/n},
\]

with the relativistic polytropic index

\[
n=3.
\]

A dimensionless relativistic parameter is introduced to investigate the departure from Newtonian stellar structure.

The resulting theoretical mass–radius relationship is compared with observational measurements.

### 3.4 Exact Zero-Temperature Fermi Equation of State

The electron degeneracy pressure is also modelled using the exact zero-temperature Fermi equation of state.

The dimensionless relativity parameter is

\[
x=\frac{p_F}{m_ec},
\]

where \(p_F\) is the electron Fermi momentum and \(m_e\) is the electron mass.

The electron number density is

\[
n_e=
\frac{(m_ec)^3}{3\pi^2\hbar^3}x^3.
\]

For a mean molecular weight per electron \(\mu_e\), the corresponding mass density is

\[
\rho=
\frac{\mu_e m_u(m_ec)^3}
{3\pi^2\hbar^3}x^3.
\]

The calculations adopt

\[
\mu_e=2.
\]

The exact Fermi equation of state is used with the TOV equations to investigate relativistic white dwarf configurations without relying on a single polytropic approximation.

---

## 4. Numerical Methodology

The theoretical stellar structure equations are solved numerically using Python.

The computational methodology includes:

1. Construction of the relevant equations of state.
2. Specification of central density or central relativity parameter.
3. Numerical integration of the stellar structure equations.
4. Identification of the stellar surface.
5. Extraction of the total gravitational mass and stellar radius.
6. Construction of theoretical mass–radius curves.
7. Comparison with observational mass–radius measurements.

### Numerical Tools

- Python
- NumPy
- SciPy
- Matplotlib
- Pandas
- Jupyter Notebook

### Numerical Techniques

- Lane–Emden equation solving.
- Numerical integration of the TOV equations.
- DOP853 and RK-based numerical integration.
- Interpolation of theoretical model sequences.
- Statistical comparison with observational measurements.

---

## 5. Observational Data

Observational white dwarf mass and radius measurements are used to examine the consistency of the theoretical models with actual stellar observations.

The analysis considers different white dwarf samples, including:

- Helium-core white dwarfs.
- Carbon–oxygen-core white dwarfs.
- Combined white dwarf observational samples.

The observational measurements are represented in terms of

\[
(M_{\mathrm{obs}},R_{\mathrm{obs}}).
\]

The theoretical predictions are compared with these measurements through mass–radius diagrams.

Observational uncertainties in mass and radius are considered in the statistical analysis.

**Note:** The original observational references and dataset provenance should be documented alongside the corresponding CSV files.

---

## 6. Results and Analysis

The principal output of the project is the theoretical mass–radius relationship obtained from different stellar structure models.

The following comparisons are investigated:

1. Newtonian polytropic models.
2. Relativistic polytropic models.
3. Exact zero-temperature Fermi equation of state with TOV equations.
4. Theoretical predictions against observational mass–radius measurements.

### Preliminary Numerical Result

For the exact zero-temperature Fermi equation of state, a representative calculation at

\[
x_c=1
\]

gives approximately

\[
M=0.510021\,M_\odot,
\]

\[
R=0.013948\,R_\odot.
\]

This corresponds to a radius of approximately

\[
R=9703.32\ \mathrm{km}.
\]

This is an illustrative numerical configuration, not a maximum-mass result.

### Statistical Analysis

The comparison between theoretical predictions and observational measurements also involves statistical analysis.

The investigation considers:

- Chi-square statistics.
- Reduced chi-square.
- Degrees of freedom.
- Goodness-of-fit probability.
- The influence of observational uncertainties.

The purpose is to assess the agreement between the theoretical models and the observational data.

---

## 7. Repository Structure

```text
white-dwarf-structure/
│
├── README.md
│
├── theoretical_framework/
│   ├── newtonian_polytrope.pdf
│   ├── relativistic_polytrope.pdf
│   └── tov_equations.pdf
│
├── data/
│   ├── He_core_WDs_full.csv
│   ├── CO_core_WDs_full.csv
│   └── all_WDs_full.csv
│
├── codes/
│   ├── lane_emden.py
│   ├── tov_polytrope.py
│   └── tov_fermi_eos.py
│
├── notebooks/
│   └── analysis.ipynb
│
├── results/
│   ├── newtonian_model.png
│   ├── relativistic_polytrope.png
│   ├── fermi_eos.png
│   └── observational_comparison.png
│
└── requirements.txt
```

*The filenames above are a proposed organisation; adjust them to match your actual files.*

---

## 8. Limitations and Scope

The present investigation focuses on idealised, non-rotating, spherically symmetric white dwarf configurations.

The models do not explicitly incorporate:

- Stellar rotation.
- Magnetic field effects.
- Finite-temperature corrections.
- Detailed nuclear composition variations.
- Accretion and evolutionary effects.

These effects may become important when investigating more realistic white dwarf configurations.

---

## 9. Future Directions

Possible extensions of this work include:

1. Investigating rotating relativistic white dwarfs.
2. Studying the influence of magnetic fields on stellar equilibrium.
3. Exploring axisymmetric relativistic stellar configurations.
4. Investigating perturbations and stability of relativistic white dwarfs.
5. Exploring gravitational-wave-related phenomena in compact stellar systems.

---

## 10. Reproducibility

The numerical calculations are implemented in Python.

To reproduce the calculations:

1. Clone or download this repository.
2. Install the required Python packages.
3. Open the Jupyter notebooks or execute the Python scripts.
4. Ensure that the observational datasets are available in the appropriate directory.
5. Run the numerical calculations to reproduce the theoretical mass–radius relationships.

Install the dependencies using:

```bash
pip install -r requirements.txt
```

---

## 11. References

The theoretical framework is based on the established literature on:

- Newtonian stellar structure and Lane–Emden theory.
- Relativistic stellar structure and the Tolman–Oppenheimer–Volkoff equations.
- Degenerate Fermi gases and white dwarf equations of state.
- Observational studies of white dwarf mass–radius relationships.

The specific publications, observational catalogues and data sources used in this investigation should be listed here.

---

**Keywords:** White Dwarfs, General Relativity, Tolman–Oppenheimer–Volkoff Equations, Fermi Equation of State, Polytropic Models, Stellar Structure, Mass–Radius Relation.
