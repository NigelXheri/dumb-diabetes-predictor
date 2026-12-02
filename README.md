# Beat the Baseline: Predicting Diabetes Progression

Can ten measurements from a first visit predict a patient's diabetes progression a year later better than simple guessing? This is Project 4 ([Beat the baseline](https://evisp.github.io/ml-handbook/projects/beat-the-baseline/)), diabetes topic (regression).

**Team:** Dion Dauti, Nigel Xherimeja, Shpëtim Shabanaj

**Status:** final analysis and deliverables are complete. Ridge was selected before test evaluation using training-only CV and the correlated-feature tie-break. Its test MAE is 42.04 (95% bootstrap interval 35.77–48.71); the four-band BMI rule scores 55.09 (48.03–62.98), with overlapping marginal intervals. See `notebook.ipynb` and `poster.pdf`.

## Data

`data/raw/diabetes.csv`: 442 patients, ten measurements and one target (`target`, disease progression one year later). It comes from scikit-learn and is saved **unscaled**, so that any scaling is learned from the training set only.

The file is committed, so the notebook runs offline. The notebook loads the data only from this file and checks its SHA-256, so a changed file stops the run with an error. If the file is missing, the notebook recreates it from scikit-learn. Field meanings and provenance are in the notebook's **Data** section.

The train/test split (353 / 89 rows) is fixed. `data/splits/test_idx.csv` lists the test rows, and the notebook stops if its split differs. Model decisions use training-only cross-validation. The test results are for final reporting only and must not be used to revise the model.

The assignment also asks each team to write down expected baseline and model scores before training. Confirm that these estimates were submitted during class; do not make retrospective guesses.

## Setup

Requires **Python 3.12 or newer** (the pinned library versions need it). Run from the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Then open `notebook.ipynb` and select the `.venv` interpreter as its kernel. To run it from top to bottom without an editor:

```bash
jupyter nbconvert --to notebook --execute --inplace notebook.ipynb
```

## Notebook sections

Data → Split → Explore → Baseline → Model → Tune → Evaluate → Explain
