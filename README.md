# Heart Failure Mortality Risk with TabPFN

## Data

* Dataset: Heart Failure Clinical Records, UCI Machine Learning Repository (299 patients), https://archive.ics.uci.edu/dataset/519/heart-failure-clinical-records (DOI 10.24432/C5Z89R, CC BY 4.0).
* No manual download is needed. The notebook loads the data from UCI at run time with `ucimlrepo`. If the download fails, it reads the copy included in `data/heart_failure_clinical_records_dataset.csv`.

## Files

```
heart_failure_tabpfn_analysis.ipynb   main notebook (analysis, figures, tables)
requirements.txt                      package versions used
figures/                              figures (PNG, SVG, PDF)
results/                              tables and intermediate results (CSV)
data/                                 local copy of the dataset (fallback)
docs/                                 final report (PDF) and defence slides
```

## Requirements

Python 3.13 and the packages in `requirements.txt` (main ones: `tabpfn`, `ucimlrepo`, `cnsplots`, `pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`). The exact versions used are also written to `results/env.txt` when the notebook runs.

## How to run

1. Install the packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Create an account on the TabPFN website and generate a personal API key here: [https://platform.priorlabs.ai/account/api-keys](https://platform.priorlabs.ai/account/api-keys). When you run the cell near the top, a box labelled `TabPFN token:` appears below it. Paste your key there and press Enter. The key is never saved in the notebook, so do not write it into the code or commit it to the repository.
3. Open `heart_failure_tabpfn_analysis.ipynb` (Jupyter, VS Code, or Google Colab) and run all cells from top to bottom. An internet connection is needed to install the packages, to check the TabPFN token and to download the dataset (a local copy is included as a fallback).

All random steps use `SEED = 42`. Small numerical differences can occur on different hardware or library versions.

## Outputs

Figures go to `figures/` and tables to `results/`. File names start with the part of the study they belong to: `fig_eda_*` (data overview), `fig_rq1_*`, `fig_rq2_*` and `fig_rq3_*` (research questions 1 to 3), and `results/*.csv` (tables and intermediate results).

## Note

The follow-up time column (`time`) is excluded from the predictors on purpose, because it is only known after the outcome occurs (data leakage).
