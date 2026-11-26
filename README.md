# Thermo-Mechanical Analysis of a Composite 2D Structure for Heat Transfer Optimization

Python Finite Element Method (FEM) simulation of steady-state heat conduction and coupled thermo-mechanical deformation in a three-material 2D composite structure under plane strain conditions. Developed as part of the **STRAINS** Master's program (Université de Lille / Centrale Lille).

## Overview
This project investigates the coupled thermal and mechanical response of a 2D heterogeneous system divided into three distinct material regions:
- **Surface 1 (Metallic Component):** Serves as the primary load-bearing region providing structural strength.
- **Surface 2 (Cooling Fluid):** Regulates system temperature through heat dissipation to ensure thermal stability.
- **Surface 3 (Insulating Layer):** Minimizes external heat transfer and prevents unwanted thermal losses.

The primary engineering objective is to determine the optimal thickness of the insulating layer (**Surface 3**) so that **no more than 1% of the thermal flux** passes through it, while evaluating the resulting thermally induced stresses and deformations across the composite structure.

## Repository Contents
- `Tzoutsa_Thomai_Electromechanical_component_with_integrated_cooling.ipynb`: Complete Jupyter Notebook containing the 2D plane-strain FEM formulation, region-wise stiffness and force vector assembly, thermal flux insulation optimization, and field visualizations.

## Key Modeling & Engineering Highlights
- **Region-Wise Stiffness & Force Assembly:** Assembles global stiffness matrices and force vectors across all three material domains using region-specific thermal conductivity, Young's modulus, Poisson's ratio, and coefficients of thermal expansion.
- **Sequential Coupled Thermo-Mechanical Formulation:** Computes the steady-state nodal temperature distribution first, then incorporates thermal strains ($\varepsilon^{\text{th}} = \alpha \Delta T$) into the plane-strain mechanical equilibrium equations.
- **Realistic Boundary Conditions & Stress Analysis:** Applies roller constraints to model practical structural supports and computes full-field displacements, total strains, Cauchy stress components, and **von Mises stress** distributions.
- **Insulation Thickness Optimization:** Determines an optimal insulating layer thickness of **0.155 mm**, restricting thermal flux leakage across Surface 3 to $\le 1\%$.


   ```bash
   git clone [https://github.com/thomaitz/Electromechanical-component-with-integrated-cooling.git](https://github.com/thomaitz/Electromechanical-component-with-integrated-cooling.git)
