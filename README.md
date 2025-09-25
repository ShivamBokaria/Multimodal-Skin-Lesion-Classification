# Welcome to Multimodal Skin Lesion Classification!

This project is all about using deep learning to help classify skin lesions from images and metadata, and also to spot common image biases (like rulers or black frames) that can sneak into medical datasets. Whether you’re a researcher, student, or just curious about medical AI, you’ll find everything you need to get started below.

## Table of Contents
- [What’s Inside?](#whats-inside)
- [What You’ll Need](#what-youll-need)
- [Setup: Getting Started](#setup-getting-started)
- [Getting the Data Ready](#getting-the-data-ready)
- [How to Train the Main Classifier](#how-to-train-the-main-classifier)
- [How to Use the Bias Classifier](#how-to-use-the-bias-classifier)
- [Where to Find Your Results](#where-to-find-your-results)
- [If You Get Stuck (Troubleshooting)](#if-you-get-stuck-troubleshooting)

## What’s Inside?
- **Multimodal skin lesion classification** using EfficientNet (images + patient info)
- **Metadata fusion** (age, sex, anatomical site, etc.)
- **Multilabel bias detection** (finds things like hair, rulers, black frames in images)

## What You’ll Need
- Python 3.7 or newer
- All the Python packages listed in `requirements.txt`

## Setup: Getting Started
1. **Grab the code:**
   ```bash
   git clone <repo-url>
   cd multimodal-skin-lesion-classification
   ```
2. **(Optional but recommended) Make a virtual environment:**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On Mac/Linux:
   source venv/bin/activate
   ```
3. **Install everything you need:**
   ```bash
   pip install -r requirements.txt
   ```

## Getting the Data Ready
- Download the [ISIC 2020 dataset](https://www.kaggle.com/nroman/melanoma-external-malignant-256) from Kaggle.
- Unzip it somewhere handy, like `./melanoma_external_256/`.
- Make sure you have:
  - `train.csv` and `test.csv` (these are your metadata files)
  - `train/train/` (all your training images)
  - `test/test/` (all your test images)

## How to Train the Main Classifier
Want to train a model to classify skin lesions? Here’s how:

**Just images:**
```bash
python train.py --save-name efficientnetb2_256_20ep --data-dir ./melanoma_external_256/ --image-size 256 \
                --n-epochs 20 --enet-type efficientnet-b2 --CUDA_VISIBLE_DEVICES 0
```

**Images + metadata (recommended!):**
```bash
python train.py --save-name efficientnetb2_256_20ep_meta --data-dir ./melanoma_external_256/ --image-size 256 \
                --n-epochs 20 --enet-type efficientnet-b2 --CUDA_VISIBLE_DEVICES 0 --use-meta
```

**What do these options mean?**
- `--save-name`: What to call your saved model and logs
- `--data-dir`: Where your dataset lives
- `--image-size`: Resize images to this size (e.g., 256)
- `--n-epochs`: How many times to train over the data
- `--enet-type`: Which EfficientNet to use (e.g., efficientnet-b2)
- `--use-meta`: Add this if you want to use metadata

## How to Use the Bias Classifier
This model helps you spot things like rulers, hair, or black frames in your images. Super useful for cleaning up your data!

**To train the bias classifier:**
```bash
python multi_classification.py --img_path ./melanoma_external_256/train/train --ann_path gans_biases.csv \
                               --mode train --model_path multiclasificator_efficientnet-b2_GAN.pth
```

**To validate how well it’s doing:**
```bash
python multi_classification.py --img_path ./melanoma_external_256/train/train --ann_path gans_biases.csv \
                               --mode val --model_path multiclasificator_efficientnet-b2_GAN.pth
```

**To run it on new images:**
```bash
python multi_classification.py --img_path ./melanoma_external_256/test/test --mode test \
                               --model_path multiclasificator_efficientnet-b2_GAN.pth --save_path annotations.csv
```

**Quick guide to the options:**
- `--img_path`: Folder with your images
- `--ann_path`: CSV with bias annotations (needed for train/val)
- `--mode`: Pick `train`, `val`, or `test`
- `--model_path`: Where to save or load your model
- `--save_path`: Where to save predictions (for test mode)

## Where to Find Your Results
- Model weights will be saved wherever you set with `--model-dir` or `--model_path`.
- Training and validation logs go into the folder you set with `--log-dir`.

## If You Get Stuck (Troubleshooting)
- Double-check you’ve installed all the requirements and are using the right Python version.
- Make sure your dataset is in the right place and has the right structure.
- If you see CUDA errors, check that your GPU is available and CUDA is set up correctly.
- Still stuck? Check the code comments and docstrings for more details, or open an issue!

