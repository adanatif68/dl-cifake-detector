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
| 2 | EDA, pre-processing, two baselines | **done** (`notebooks/01_eda_baseline.ipynb`, `report/DL_Project_Week_2_Report.docx`) |
| 3 | Improved model, cross-generator tests | todo |
| 4 | Deployment, final report, slides | todo |

## Dataset
[CIFAKE](https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images): 120,000 RGB images of 32 x 32 pixels.
REAL = CIFAR-10 photos, FAKE = images generated with Stable Diffusion. Official split: 100,000 train / 20,000 test, balanced 50/50.

**The dataset is not stored in this repo.** The notebook downloads it with `kagglehub` (Colab uses a cached copy).
To use a local copy, set `DATASET_PATH` in the download cell to a folder that contains `train/` and `test/`.

## Pre-processing and split
- **Duplicates:** every image is hashed (MD5 of its pixels). 920 repeated images inside train and 378 train images that also appear in test were removed from train (1,298 in total, all FAKE). The 38 repeated images inside the official test set were kept.
- **Split:** the official test folder is the test set; 15 % of the cleaned training data is the validation set (stratified, `random_state=42`).
- **Normalisation:** Logistic Regression uses 8 x 8 x 3 = 192 pixel features standardised with a scaler fitted on train only; the CNN divides pixels by 255.

| Set | Images | Share | REAL | FAKE |
|---|---|---|---|---|
| Training | 83,896 | 70.7 % | 42,500 | 41,396 |
| Validation | 14,806 | 12.5 % | 7,500 | 7,306 |
| Test | 20,000 | 16.8 % | 10,000 | 10,000 |

## How to run the Week 2 notebook
1. Open `notebooks/01_eda_baseline.ipynb` in Google Colab and choose **Runtime > Change runtime type > T4 GPU**.
2. Click **Runtime > Run all**. The first cell installs `kagglehub`; Colab already has the other packages (versions in `requirements.txt`).
3. The notebook runs top to bottom: download and load -> EDA and duplicate cleaning -> split -> Baseline 1 (Logistic Regression) -> Baseline 2 (simple CNN) -> TensorBoard -> one test evaluation.
4. Outputs: `figures/` (plots), `results/` (CSV tables), `models/baseline_cnn.keras`, `logs/` (TensorBoard) and `week2_outputs.zip` with all of them.

Reproducibility: seed **42** in Python, NumPy and TensorFlow; stratified split; scaler fitted on training data only; the official test set is evaluated once.

## Baseline results (test set, 20,000 images)
Google Colab, Tesla T4 GPU, seed 42. FAKE is the positive class.

| Model | Accuracy | Precision | Recall | F1-score | Macro F1 | Training time |
|---|---|---|---|---|---|---|
| Baseline 1: Logistic Regression (192 pixel features, C = 10) | 0.6570 | 0.6581 | 0.6538 | 0.6559 | 0.6570 | 14.77 s |
| Baseline 2: Simple CNN (3 conv blocks, 355,649 parameters) | **0.9478** | 0.9359 | 0.9614 | **0.9485** | 0.9478 | 1.73 min |

- The CNN stopped early after epoch 10; the weights of epoch 7 (lowest validation loss, 0.1470) were restored.
- Confusion matrices: `figures/06_confusion_matrices.png` · training curves: `figures/04_logreg_training_curves.png`, `figures/05_cnn_training_curves.png` · TensorBoard: `figures/07_tensorboard_runs.png`, `figures/08_tensorboard_epoch_accuracy.png`.

**Week 3 target:** beat the CNN baseline (test accuracy 0.9478, F1-score 0.9485).

## Repository layout
```
notebooks/01_eda_baseline.ipynb   Week 2 notebook (EDA, pre-processing, two baselines)
figures/                          plots and TensorBoard screenshots from the Colab run
results/                          result tables (CSV)
report/                           Week 2 report
docs/GITHUB_WORKFLOW.md           branch and pull request steps for the team
requirements.txt  .gitignore  README.md
```
