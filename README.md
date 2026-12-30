# Cross-Generator AI-Generated Image Detection with Explainability on CIFAKE

[![Live demo](https://img.shields.io/badge/live%20demo-Vercel-black)](https://fakeimagedetection.vercel.app/)
![Python](https://img.shields.io/badge/python-3.13-blue)
![TensorFlow](https://img.shields.io/badge/tensorflow-2.22-orange)

A ResNet-50 that tells real photographs from AI-generated images and shows which part of the image drove the answer.

**Live demo:** https://fakeimagedetection.vercel.app/

## Problem
AI-generated images are now hard to tell apart from photographs and can be used for fake news, false evidence and scams. Most detectors are tested only on clean images from one generator. This project also tests compressed and blurred images and fakes from a generator that was never used in training.

## Dataset
| | |
|---|---|
| Name | [CIFAKE](https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images) |
| Size | 120,000 RGB images of 32 x 32 pixels (100,000 training, 20,000 test) |
| Classes | REAL (CIFAR-10 photographs) and FAKE (Stable Diffusion 1.4) |
| Licence | MIT, as stated on the dataset card |
| Unseen-generator test | 2,000 fakes made with `google/ddpm-cifar10-32` (Apache 2.0) |

1,298 duplicate training images were removed. The rest was split with seed 42 into 83,896 training and 14,806 validation images. **The dataset is not stored in this repo**; the notebooks download it with `kagglehub`.

## Method
![Method](figures/week4/00_method.png)

- **Baseline:** a CNN with three convolution blocks, trained from scratch (355,649 parameters).
- **Proposed model:** ResNet-50 with ImageNet weights (MIT licence), fine-tuned in two stages with JPEG and blur augmentation, label smoothing and AdamW.
- **Third candidate:** EfficientNetB0 from Keras Applications (Apache 2.0) with the same recipe.
- **Explanations:** Grad-CAM heat maps.

## Results
CIFAKE test set, 20,000 images. FAKE is the positive class. Mean ± standard deviation over the training seeds.

| Model | Accuracy | F1 | F1 lost under JPEG / blur | DDPM fakes found |
|---|---|---|---|---|
| Baseline CNN (3 seeds) | 0.9443 ± 0.0014 | 0.9447 ± 0.0013 | 26.35 % | 4.6 % |
| **ResNet-50 (3 seeds)** | **0.9731 ± 0.0015** | **0.9731 ± 0.0014** | **1.89 %** | 5.2 % |
| EfficientNetB0 (1 seed) | 0.9496 | 0.9494 | not reported | 8.8 % |

![Robustness](figures/week4/08_robustness.png)

**Main limitation:** no model recognises fakes from DDPM, a generator that was not used in training. The answer is a hint and not proof that a picture is real or fake.

## How to run
```bash
git clone https://github.com/adanatif68/dl-cifake-detector.git
cd dl-cifake-detector
pip install -r requirements.txt
```
**Train and evaluate** (a GPU is needed; about 1.5 hours on a free Colab T4):
```bash
jupyter notebook notebooks/02_improved_model.ipynb
```
Run all cells. In Google Colab, open the notebook, choose **Runtime > Change runtime type > T4 GPU** and click **Run all**. The notebook writes plots to `figures/`, tables to `results/` and the model for the web app to `models/`.

**Use the app:** open https://fakeimagedetection.vercel.app/ and add an image.

## Repository layout
```
notebooks/01_eda_baseline.ipynb     Week 2: data exploration, cleaning, split, two baselines
notebooks/02_improved_model.ipynb   Weeks 3 and 4: three models, robustness, DDPM test, ablation, Grad-CAM
figures/   results/                 plots and tables (final ones in week4/)
report/                             final report and slides
docs/GITHUB_WORKFLOW.md             branch and pull request steps
```

## Team
| Member | Roll number | Main work | Branch |
|---|---|---|---|
| Muhammad Adan Atif | TF2024AI052 | Problem, data pipeline, baseline CNN, web demo | `week4-adan` |
| Abdul Moqeet Butt | F2024AI042 | Literature review, EfficientNetB0, Grad-CAM | `week4-moqeet` |
| Muhammad Abdullah | F2024AI015 | ResNet-50, Optuna search, ablation, saved model | `week4-abdullah` |
| Raheeq ur Rehman | F2024AI020 | Evaluation, error analysis, robustness tests, DDPM test set | `week4-raheeq` |

Instructor: Sir Muhammad Haseeb, Deep Learning Lab (AI335L), NASTP Institute of Information Technology.

## References
1. J. J. Bird and A. Lotfi, "CIFAKE: Image classification and explainable identification of AI-generated synthetic images," *IEEE Access*, vol. 12, pp. 15642-15650, 2024.
2. K. He, X. Zhang, S. Ren, and J. Sun, "Deep residual learning for image recognition," in *Proc. IEEE CVPR*, 2016, pp. 770-778.
3. M. Tan and Q. V. Le, "EfficientNet: Rethinking model scaling for convolutional neural networks," in *Proc. ICML*, 2019.
4. R. R. Selvaraju et al., "Grad-CAM: Visual explanations from deep networks via gradient-based localization," in *Proc. IEEE ICCV*, 2017, pp. 618-626.
5. J. Ho, A. Jain, and P. Abbeel, "Denoising diffusion probabilistic models," in *Proc. NeurIPS*, vol. 33, 2020, pp. 6840-6851.
6. U. Ojha, Y. Li, and Y. J. Lee, "Towards universal fake image detectors that generalize across generative models," in *Proc. IEEE/CVF CVPR*, 2023.
