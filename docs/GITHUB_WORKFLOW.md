# GitHub workflow for Week 2

Repo: https://github.com/adanatif68/dl-cifake-detector

Every member works on an own branch and opens one pull request. The branches are merged in this order,
and each member creates the branch from `main` only after the previous pull request was merged.

| Order | Member | Branch | Files added |
|---|---|---|---|
| 1 | Muhammad Adan Atif | `adan-eda` | README (first version), .gitignore, requirements.txt, notebook, EDA figures 01-03, results/eda_summary.csv |
| 2 | Abdul Moqeet Butt | `moqeet-baselines` | figures 04, 05 (training curves), 07, 08 (TensorBoard), results/logreg_c_search.csv, results/cnn_history.csv |
| 3 | Muhammad Raheeq | `raheeq-evaluation-report` | figures/06_confusion_matrices.png, test results and per-class reports, report/DL_Project_Week_2_Report.docx |
| 4 | Muhammad Abdullah | `abdullah-preprocessing-readme` | results/data_split.csv, results/experiment_setup.csv, final README, this file |

## Steps for each member (GitHub website)
1. Open the repo and make sure the previous pull request is merged.
2. Click the branch dropdown (`main`), type your branch name and click **Create branch ... from main**.
3. With your branch selected, click **Add file > Upload files** and drag in the folders from your zip.
4. Write a commit message, choose **Commit directly to your branch** and click **Commit changes**.
5. Click **Compare & pull request**, check that it is `base: main <- compare: your-branch`, and add a teammate as **Reviewer**.
6. The reviewer opens **Files changed**, clicks **Review changes > Approve**, then **Merge pull request**.

## Steps with Git (command line)
```bash
git checkout main && git pull
git checkout -b moqeet-baselines
# copy your files into the repo folder
git add -A
git commit -m "Add baseline training curves and TensorBoard screenshots"
git push -u origin moqeet-baselines
```

## Rules
- Never commit the dataset (it is in `.gitignore`); the notebook downloads it.
- Do not push directly to `main` after the first commit; use pull requests.
- Commit `figures/` and `results/` so the grader can see the results without running the notebook.
