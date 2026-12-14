# biodegradable-polyester-tg-ml
# Predicting the glass transition temperature (Tg) of biodegradable polyesters from RDKit descriptors

Descriptor-based ensemble machine learning on a curated set of 103 biodegradable-class aliphatic polyesters, with honest validation for a small, chemically clustered dataset and SHAP interpretation.

**Author:** [Modupe Awotidebe] | **Contact:** [awotidebemodupe@gmail.com] | 
## Summary

- **Question:** how well can the Tg of biodegradable polyesters be predicted from RDKit descriptors of their oligomers?
- **Data:** 103 polyesters selected from the curated PolyMetriX Tg dataset (experimental Tg, 7,367 polymers in total).
- **Models:** Random Forest, XGBoost and a multilayer perceptron, compared with a mean baseline.
- **Validation:** random 5-fold CV **and** grouped 5-fold CV, where whole chemical families (Butina clusters of Morgan fingerprints) are held out together. Grouped CV is the honest estimate for new chemistries.
- **Interpretation:** SHAP on the best model.

## Main results (103 polymers, pentamer oligomers)

Cross-validated, mean ± sd across folds; pooled R² uses all out-of-fold predictions together.

| Model | Grouped RMSE (°C) | Grouped pooled R² | Random RMSE (°C) | Random pooled R² |
|---|---|---|---|---|
| Mean baseline | 41.18 ± 10.82 | -0.180 | 38.29 ± 5.32 | -0.013 |
| Random Forest | 32.42 ± 12.51 | 0.257 | 27.41 ± 6.88 | 0.462 |
| XGBoost | 31.24 ± 13.40 | 0.310 | 29.19 ± 6.71 | 0.397 |
| MLP | 33.38 ± 9.84 | 0.116 | 27.16 ± 5.36 | 0.484 |

**What this means.** The models beat the baseline on unseen chemical families, but only coarsely: an error of about 30 °C on a 218 °C range. Differences between the three models are within fold-to-fold noise, hyperparameter tuning did not help (nested CV), and a stricter 88-polymer subset showed no clear gain over the baseline. The top SHAP features were `MaxPartialCharge` and `SPS`, stable between trimer and pentamer oligomers. 


## Selecting "biodegradable-class" polyesters

1. A structural filter keeps repeat units with an ester bond on the main chain, containing only C, H and O and no aromatic rings. It is applied to a head-to-tail dimer so that esters formed across the repeat-unit junction (e.g. PLA, PCL) are detected and side-chain esters, carbonates, anhydrides and carbamates are excluded.
2. Each remaining polymer was reviewed manually.
3. Biodegradability was classified from the literature and chemical judgement, not measured.

## Limitations

- Small dataset (103 polymers) with large fold-to-fold variability and no external test set.
- Most Tg values come from a single reported measurement, so label noise is unknown.
- Narrow Tg range (-78.6 to 139.6 °C); few high-Tg examples.
- Biodegradability depends on the chosen standard and is classified, not measured.
- `MaxPartialCharge` is a maximum over atoms and may partly reflect chain-end groups introduced by capping; descriptors based on binned surface areas are hard to relate to specific structures.
- Not suitable for designing to a target Tg; at most for coarse screening.

## Data and attribution

- Tg data: PolyMetriX curated Tg dataset, Zenodo DOI 10.5281/zenodo.15210035, licensed CC BY 4.0. 
- Descriptors: RDKit. Models: scikit-learn and XGBoost. Interpretation: SHAP.

## License

Code: [MIT]. 

