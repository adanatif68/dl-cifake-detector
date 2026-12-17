# Cross-Generator AI-Generated Image Detection with Explainability on CIFAKE

Deep Learning semester project (AI335L). The model classifies 32 x 32 images as REAL or AI-generated (FAKE).

**Team**

| Member | Registration ID | Week 2 branch |
|---|---|---|
| Muhammad Adan Atif | TF2024AI052 | `adan-eda` |
| Abdul Moqeet Butt | F2024AI042 | `moqeet-baselines` |
| Muhammad Raheeq | F2024AI020 | `raheeq-evaluation-report` |
| Muhammad Abdullah | F2024AI015 | `abdullah-preprocessing-readme` |

## Project status
| Week | Content | Status |
|---|---|---|
| 1 | Proposal, literature table, repo | done |
| 2 | EDA, pre-processing, two baselines | in progress |
| 3 | Improved model, cross-generator tests | todo |
| 4 | Deployment, final report, slides | todo |

## Dataset
[CIFAKE](https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images): 120,000 RGB images of 32 x 32 pixels.
REAL = CIFAR-10 photos, FAKE = images generated with Stable Diffusion. Official split: 100,000 train / 20,000 test, balanced 50/50.

**The dataset is not stored in this repo.** The notebook downloads it with `kagglehub` (Colab uses a cached copy).
To use a local copy, set `DATASET_PATH` in the download cell to a folder that contains `train/` and `test/`.

## How to run the Week 2 notebook
1. Open `notebooks/01_eda_baseline.ipynb` in Google Colab and choose **Runtime > Change runtime type > T4 GPU**.
2. Click **Runtime > Run all**. The first cell installs `kagglehub`; Colab already has the other packages (versions in `requirements.txt`).
3. The notebook runs top to bottom: download and load -> EDA and duplicate cleaning -> split -> Baseline 1 (Logistic Regression) -> Baseline 2 (simple CNN) -> TensorBoard -> one test evaluation.
4. Outputs: `figures/` (plots), `results/` (CSV tables), `models/baseline_cnn.keras`, `logs/` (TensorBoard) and `week2_outputs.zip` with all of them.

Reproducibility: seed **42** in Python, NumPy and TensorFlow; stratified split; scaler fitted on training data only; the official test set is evaluated once.

## Repository layout
```
notebooks/01_eda_baseline.ipynb   Week 2 notebook (EDA, pre-processing, two baselines)
figures/                          plots from the Colab run
results/                          result tables (CSV)
report/                           Week 2 report
docs/GITHUB_WORKFLOW.md           branch and pull request steps for the team
requirements.txt  .gitignore  README.md
```
