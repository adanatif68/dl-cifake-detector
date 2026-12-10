# dl-cifake-detector
Detector for low-resolution (32×32) AI-generated images trained on CIFAKE. Unlike standard benchmarks limited to clean Stable Diffusion 1.4 outputs, this project evaluates cross-generator generalization and real-world robustness against image degradations like JPEG compression and Gaussian blur.

# Cross-Generator AI-Generated Image Detection with Explainability on CIFAKE

**Course:** AI335L / CS455L | **Instructor:** M. Haseeb

## Problem Statement
Detectors trained on CIFAKE (32×32 images, real vs. Stable Diffusion 1.4) achieve high in-distribution accuracy but are rarely tested across unseen image generators or under JPEG compression and blur. This project builds a detector trained on CIFAKE, evaluates cross-generator generalization and compression/blur robustness, and explains predictions using Grad-CAM.

## Dataset
- **Primary Dataset:** CIFAKE: Real and AI-Generated Synthetic Images on Kaggle (120,000 RGB images at 32×32: 100,000 train, 20,000 test; 50/50 REAL/FAKE balance).
- **Unseen-Generator Set:** External generator subset resized to 32×32 for cross-generator testing (source and license finalized in Week 2).
- *Note: Full dataset files are not stored in this repository; see `data/` for download instructions.*

## Team Members
- Member 1: Muhammad Adan Atif, TF2024AI052, GitHub: adanatif68.
- Member 2: Muhammad Abdullah, F2024AI015, GitHub: Abdullah-12444
- Member 3: Abdul Moqeet Butt, F2024AI042, GitHub: abdulmoqeetbutt
- Member 4:  Muhammad Raheeq, F2024AI020, GitHub: Muhammad-Raheeq


## Repository Structure
- `data/` — Download scripts or small sample images
- `notebooks/` — Google Colab / Jupyter experiments
- `src/` — Modular scripts for preprocessing, training, evaluation, and Grad-CAM
- `models/` — Saved model checkpoints or links
- `reports/` — Proposal, 8+ paper literature table, final report, and slides
- `app/` — Gradio or Streamlit web application
