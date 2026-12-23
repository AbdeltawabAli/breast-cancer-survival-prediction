# Breast Cancer Survival Prediction

An educational notebook for comparing supervised models on a tabular breast cancer dataset. The target is the dataset's recorded `Status` category. This is classification, not a model of time to an event or a clinical risk tool.

## How it works

```mermaid
flowchart LR
    A[Authorized CSV] --> B[Feature preparation]
    B --> C[Encoding and scaling pipeline]
    C --> D[Stratified model search]
    D --> E[Held-out evaluation]
```

- Separates the `Status` label and leaves out selected columns before fitting.
- Places numeric scaling and categorical encoding in a scikit-learn pipeline.
- Compares classifier families including k-nearest neighbors, logistic regression, trees, and ensembles. The notebook also includes a histogram gradient boosting experiment.
- Inspects held-out predictions with classification metrics and a confusion matrix.

## Run locally

**Stack:** Python, Jupyter Notebook, pandas, NumPy, scikit-learn, Matplotlib, and Seaborn.

1. Clone or download the repository. Obtain an authorized copy of `Breast_Cancer.csv` independently.
2. Change the notebook's recursive Kaggle `glob` to point at your local copy; do not commit the data or record-level outputs.
3. From the project folder, run:

   ```bash
   python -m pip install notebook numpy pandas matplotlib seaborn scikit-learn
   jupyter notebook breast-cancer-survival-prediction.ipynb
   ```

4. Review the inputs, then run the cells from the top. The archive does not include a trained model or verified run results.

## Repository layout

- [`breast-cancer-survival-prediction.ipynb`](breast-cancer-survival-prediction.ipynb): Data preparation, classifier comparison, and evaluation.
- [`NOTICE`](NOTICE): Original Kaggle source and archive notes.
- [`LICENSE`](LICENSE): License terms.

## Scope

No patient data, model artifacts, or saved outputs are included. Do not use this notebook to advise patients or make clinical decisions.

## Source

Archived from [Breast Cancer Survival Prediction on Kaggle](https://www.kaggle.com/code/abdeltawabali/breast-cancer-survival-prediction). See the [notice](NOTICE) for preservation details.
