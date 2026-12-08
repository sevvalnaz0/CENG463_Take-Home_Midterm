# CENG 463 – Take-Home Midterm

Şevval Naz Sönmez (310201047)

One Jupyter notebook answers Questions 1–5. Q1, Q2, Q4 and Q5 use the Titanic dataset; Q3 uses Auto MPG.

## Contents

| Path | What it is |
|---|---|
| `CENG463_midterm.ipynb` | All code, outputs and written answers (Q1–Q5) |
| `titanic.csv`, `mpg.csv` | Datasets (seaborn-data copies). If missing, the notebook downloads them. |
| `results/figures/` | All figures as PNG (created by the notebook) |
| `results/tables/` | All result tables as CSV (created by the notebook) |
| `results/environment.txt` | Hardware and software used for the run (created by the last cell) |
| `report/` | Report PDF and LaTeX source |
| `requirements.txt` | Python packages |

## How to reproduce

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace CENG463_midterm.ipynb
```

Or open the notebook in Jupyter / VS Code and choose **Run All**. A full run takes about 6 minutes on a laptop CPU.
All random processes use the seed 42. Training and inference times in Question 5 depend on the machine, so they can
differ slightly from the report; the final model choice uses a two-level cost score, so it does not change with these small differences.

### Google Colab
Open the notebook in Colab (File → Upload notebook, or open it from GitHub) and choose **Runtime → Run all**.
The datasets are downloaded automatically.

## Data sources
- Titanic: seaborn-data, https://github.com/mwaskom/seaborn-data (derived from the titanic3 data of F. Harrell and T. Cason)
- Auto MPG: UCI Machine Learning Repository, https://doi.org/10.24432/C5859H
