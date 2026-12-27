# Cirrhosis Patient Survival Prediction – Machine Learning in Biomedicine

Final project of the course *Machine Learning in Biomedicine* (Biomedical Engineering, Universidad San Pablo CEU, 2026–2027).
Author: Alex Martínez Fernández.

The goal is to predict whether a patient with primary biliary cholangitis (PBC) dies during follow-up, using routine clinical and laboratory data. The work has two parts:

1. **Altair AI Studio**: data preparation, feature selection and comparison of nine classification models.
2. **Python (Google Colab)**: the same analysis with scikit-learn and a neural network with Keras. *(in progress)*

## Dataset

**Cirrhosis Patient Survival Prediction** (UCI Machine Learning Repository, id 878). The data come from a Mayo Clinic study on PBC carried out between 1974 and 1984. There are 418 patients and 17 clinical attributes. The label used here is `Dead` (Status = D, 161 patients) against alive (Status = C or CL, 257 patients).

> Dickson, E., Grambsch, P., Fleming, T., Fisher, L., & Langworthy, A. (1989). *Cirrhosis Patient Survival Prediction* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5R02G
> Licensed under CC BY 4.0.

## Repository structure

```
data/cirrhosis.csv            original dataset (UCI 878)
aistudio/processes/           AI Studio processes (.rmp), in execution order
aistudio/figures/             screenshots of every step and result (01–69)
aistudio/LOG_data_preparation.md   log of the data preparation (in Spanish)
aistudio/LOG_models.md             log of the modelling and evaluation (in Spanish)
notebooks/                    Python / Colab notebooks (in progress)
```

| Process | What it does |
|---|---|
| `01_preparacion.rmp` | Import, missing values ("NA"), Age in years, label `Dead`, attribute roles |
| `02_exploracion.rmp` | Statistics, correlation matrix and visual exploration |
| `03_transformacion.rmp` | Imputation (NoTrial category for Drug), logarithm of skewed attributes, Z-transformation |
| `04_pesos_atributos.rmp` | Information gain, gain ratio, chi-squared, correlation and Relief weights |
| `05_forward_selection.rmp` | Forward selection with a decision tree (10-fold cross-validation) |
| `06_modelos_completo.rmp` | Nine models with the 17 attributes, 10-fold cross-validation and T-Test |
| `07_modelos_reducido.rmp` | The same nine models with the reduced set of 6 attributes |

## Main results (AI Studio, 10-fold cross-validation)

| Model | Attributes | Accuracy | Kappa | Sensitivity (dead) |
|---|---|---|---|---|
| Vote (tree + Naive Bayes + k-NN) | 17 | 78.25 % | 0.525 | 63.35 % |
| SVM | 17 | 77.75 % | 0.506 | 59.01 % |
| Naive Bayes | 17 | 77.51 % | 0.517 | 67.08 % |
| SVM | 6 | 77.03 % | 0.488 | 56.52 % |
| Naive Bayes | 6 | 76.06 % | 0.480 | 62.11 % |
| Decision Tree | 17 | 70.12 % | 0.337 | 48.45 % |

The differences between the best models are not statistically significant (paired T-Test, alpha = 0.05). Naive Bayes gives the best balance between sensitivity, stability and interpretability. The reduced set (log_Bilirubin, Prothrombin, log_Copper, Albumin, Stage, Ascites) keeps almost all the useful information.
