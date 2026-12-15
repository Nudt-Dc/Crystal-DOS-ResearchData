# MP cluster holdouts · Supporting Information S11

This retrospective evaluation uses 5,726 distinct Materials Project crystals held out by structure cluster, including 822 without usable DOS. Each fitted model predicts from crystal structure alone. Nine clusters, three label budgets (1%, 5%, 10%), three training seeds and three training conditions give 243 runs. All nine held-out clusters enter the primary estimates. See [protocol.md](protocol.md) for the analysis specification.

## Files and units

- `signed_errors.csv.gz` has 154,602 unique (run_id, material_id) pairs. K_error_GPa and G_error_GPa are prediction minus reference for bulk and shear modulus, respectively. Join run_id to [validation_runs.csv](../validation_runs.csv) for the fitted model, fold, seed, arm, label budget and training standard deviations. Join fold and material_id to the MP test rows of [membership.csv.gz](../membership.csv.gz).
- `reference_summary.csv` gives counts, means and medians in GPa and population variances in GPa² by target and sample. The scope loco_09_label5 is the labeled 5% training subset for fold 09. The variance supplies the denominator for R². Medians are provided directly because signed errors alone do not determine them.
- `nitrogen_flag.csv` gives one indicator per MP crystal (1 if the formula contains nitrogen, 0 otherwise), including the training population.
- `run_metrics.csv`, `seed_metrics.csv`, `fold_metrics.csv` and `metrics.csv` report the results by run, seed, fold and pooled sample. Table S15 uses material-weighted MAE and unweighted mean fold MAE (macro_MAE), both in GPa.
- `contrasts.csv` gives Paired minus control differences and 95% intervals in GPa (Table S16). `fold_differences.csv` separates the same comparisons by cluster. The intervals are conditional on the fitted models and clusters.
- `bias.csv` compares cluster 09 with the remaining eight clusters pooled by material. The field n counts crystals and rows counts crystal–seed pairs. Prediction, bias and MAE are in GPa. The over_fraction column counts the fraction of positive signed errors.
- `SHA256SUMS.txt` uses paths relative to the parent directory, jctc_20261215.

Follow the [reproduction instructions](https://github.com/Nudt-Dc/Crystal-DOS/tree/main/jctc_20261215/mp_holdout) with both complete repositories. This extension contains derived errors and summaries. Original per-crystal reference labels, structures, spectra and fitted weights are outside this release.
