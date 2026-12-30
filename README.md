# An Uncertainty-Aware and Interpretable Machine Learning Framework for Rapid Lateral Displacement Prediction in Deep Basements with High-Rise Buildings

ML-based tool for prediction of effective fixed-base level

## Overview

This tool uses a machine learning (XGBoost) surrogate for rapid prediction of the maximum lateral displacement (mm) at the effective fixed-base level of deep basements with high-rise buildings under nonlinear soil-structure interaction (SSI). The data set consists of 54 nonlinear three-dimensional finite element (FE) cases of 18 structures computed in OpenSees. The cases were divided by structure before the training part was augmented to 600 rows, and accuracy was measured only on FE cases of unseen structures. In nested grouped cross-validation, XGBoost reached R² = 0.87, MAE = 0.65 mm and RMSE = 1.21 mm. For a soil type absent from training, R² fell to 0.73.
The tool is valid only within the sampled ranges, e.g. W<sub>t</sub> = 0.05–0.20 m and B<sub>d</sub> = −3.2 to −9.6 m, and is intended for comparing alternatives in preliminary design.
![Main Page GUI](https://github.com/Pouyazarbipour/An-Uncertainty-Aware-and-Causal-Machine-Learning-Framework-for-Rapid-Lateral-Displacement/blob/main/Capture.JPG)

## Data Range and Parameters

The model uses the following input parameters, categorized into categorical and numerical features. These are derived from OpenSees simulations, soil properties, and structural details for square and rectangular plans across three soil types (Backfill, Clay, Sand).

### Categorical Features

* **Soil_type**: Backfill, Clay, Sand
* **Plan_type**: Square, Rectangular

### Numerical Features

* **Soil Unit Volume Weight (γ, kN/m³)**
* **Soil Static Pressure Coefficient (K0, -)** 
* **Lateral Soil Pressure (LSP, kN/m²)**
* **Normal Force (NF, kN)**
* **Frictional Force between Soil and Wall (FFSW, kN)**
* **Wall thick (Wt, m)**
* **Basement depth (Bd, m)**
* **Axial forces in frictional elements (FFP, kN)**
* **Shear force (V2, kN)** 
* **Shear force (V3, kN)**

### Target (Output)

* **Displacement**
  Displacement of basement stories, used to identify the effective fixed-base level where:
  Dis ≤ 0.02 × first-floor displacement.

## Model and Prediction Approach

The ML method was chosen for its high predictive accuracy and efficiency with large datasets, particularly suited for regression tasks and capturing complex non-linear relationships. A Bootstrap approach is employed to estimate prediction uncertainty by repeatedly sampling the training data with replacement and training multiple XGBoost models. The standard deviation of the predictions quantifies variability, and a 95% confidence interval is calculated as `prediction ± 1.96 × standard deviation`. An upper bound prediction (`prediction + standard deviation`) is also provided for conservative estimates, approximately at the 84th percentile.

For detailed guidance, refer to the [User & Technical Manual](https://github.com/Pouyazarbipour/An-Uncertainty-Aware-and-Causal-Machine-Learning-Framework-for-Rapid-Lateral-Displacement).

## Downloads

- [Download the Software](https://drive.google.com/file/d/1783JzYevSCkzFqaus8xJcbgpNSvORKgS/view?usp=sharing)
- [Download User & Technical Manual](https://github.com/Pouyazarbipour/An-Uncertainty-Aware-and-Causal-Machine-Learning-Framework-for-Rapid-Lateral-Displacement)

## About

The underlying research is based on:

> Zarbipour, P., Nasimi, Sh. &  Yazdani, M., (2026). An Uncertainty-Aware and Interpretable Machine Learning Framework for Rapid Lateral Displacement Prediction in Deep Basements with High-Rise Buildings. *Journal of Engineering Research*.

Programmed by Pouya Zarbipour. For questions or feedback, please contact [pouyazarbipour@gmail.com](mailto:pouyazarbipour@gmail.com).

## Disclaimer

This tool aims to improve prediction of effective fixed base level and enhance design reliability. Please refer to the User & Technical Manual for information on intended use and limitations.
