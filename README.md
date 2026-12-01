# kryzokit notebooks

| File | What it is |
|---|---|
| `breast_cancer_kryzokit.ipynb` | Breast cancer diagnosis (complete data): EDA, preprocessing, model build |
| `titanic_missing_data_kryzokit.ipynb` | Titanic survival (real missing data): missing-data strategies, model build |
| `titanic.csv` | Titanic data (seaborn-data copy); used if the notebook cannot download it |

## Run
```bash
pip install -r requirements.txt
jupyter notebook
```
Run the notebooks top to bottom. Each cell that uses kryzokit has a comment starting with `# kryzokit:`.
The notebooks are saved with their outputs; re-running writes `model.joblib` / `metrics.json` (breast cancer)
and `titanic_model.joblib` / `titanic_metrics.json` (Titanic) into the same folder.
Note: kryzokit's `train_test_split` takes `seed=`, not `random_state=`.
