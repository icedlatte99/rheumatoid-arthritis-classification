# Testing for patient subgroups in rheumatoid arthritis laboratory data

A clustering study and dataset audit of rheumatoid arthritis (RA). Yusur Ali Alwash. COMP6601 final project, Department of Computer Science, Sultan Qaboos University.

## Research question
Do routine laboratory tests in the RA records of a public dataset define reproducible patient subgroups, and if not, is the reason methodological or a property of the data?

## Main findings
- Cluster quality in the RA records never exceeds that of column-permuted data.
- The same pipeline, using k-means, detects planted groups separated by one standard deviation.
- On held-out patients (80/20, five splits), clusters replicate no better than in column-permuted data.
- Within every disease label, real records cannot be told apart from records shuffled column by column (AUC 0.487 to 0.499). We do not know why; the data authors should be asked.

## Repository contents
- `RA_Unsupervised_Analysis_final.ipynb`: all analyses
- `results/`: tables and figures produced by the notebook
- `Paper/`: report source (`main.docx`), report PDF and figures
- `requirements.txt`: library versions

## Data
Mahdi, Jahani and Abd (2025), *Diagnosis of rheumatic and autoimmune diseases dataset*, Data in Brief, doi:10.1016/j.dib.2025.111623. Source: Harvard Dataverse, doi:10.7910/DVN/VM4OR3 (CC BY 4.0; downloaded 1 November 2026). An unmodified copy, `Rheumatic and Autoimmune Disease Dataset.xlsx`, is included in the root of this repository.

## Reproduce
1. Install Python 3.13, then run `pip install -r requirements.txt`
2. Open `RA_Unsupervised_Analysis_final.ipynb` and choose *Restart and Run All* (about 15 to 25 minutes on 2 CPU cores, 8 GB RAM).
3. Tables (CSV) and figures (PNG, 300 dpi) are written to `results/`. Random seeds are fixed in the code.

## Where each table and figure comes from
| Report item | File | Notebook section |
|---|---|---|
| Table 1 | written by hand from the cited papers | - |
| Table 2 | `results/threshold_sizes.csv`, `stability_ari.csv`, `balanced_weights.csv` | 6, 7 |
| Table 3 | `results/selection_comparison.csv`, `random_subsets.csv`, `expert_clustering.csv` | 9 to 12 |
| Table 4 | `results/reference_models.csv`, `reference_delta.csv`, `reference_seronegative.csv` | 17 |
| Table 5 | `results/audit_models.csv`, `audit_shuffle_difference.csv` | 16 |
| Table 6 | `results/audit_joint_structure.csv` | 16 |
| Fig. 1 | `results/fig_audit_ranges.png` | 16 |
| Fig. 2 | pipeline diagram drawn for the manuscript (`Paper/main.docx`) | - |
| Fig. 3 | `results/fig_null.png` | 13 |
| Fig. 4 | `results/fig_positive_control.png` | 14 |
| Table A1 | `results/imputation_numeric.csv` | 5 |
| Table A2 | `results/positive_control_selection.csv` | 14 |
| Table A3 | `results/cluster_profiles.csv` | 9 to 12 |
| Table A4 | `results/holdout_validation.csv`, `holdout_selected.csv` | 18 |
| Fig. A1 | `results/fig_missing.png` | 4 |
| Fig. A2 | `results/fig_ranges.png` | 3 |
| Fig. A3 | `results/fig_indices.png` | 9 to 12 |
| Fig. A4 | `results/fig_pca_famd.png` | 8 |
| Fig. A5 | `results/fig_importance.png` | 9, 10 |
