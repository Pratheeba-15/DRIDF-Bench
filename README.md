# DRIDF-Bench
A Synthetic Near-Duplicate Image Benchmark for Distortion-Aware Image Similarity and Duplicate Detection.
# DRIDF-Bench

## 1. Overview

DRIDF-Bench is a synthetic benchmark designed to evaluate image similarity and near-duplicate image detection under different levels of image distortion.

The benchmark is constructed using images from the CIFAR-10 training dataset. It generates synthetic near-duplicate images by applying multiple image transformations and evaluates their effect on image similarity and duplicate detection methods.

## 2. Source Dataset

The benchmark uses the CIFAR-10 dataset.

- Dataset: CIFAR-10
- Source: University of Toronto
- Partition used: Training set
- Number of selected source images: 300
- Image resolution: 224 × 224 pixels
- Selection seed: 42

CIFAR-10 is downloaded automatically through the torchvision dataset interface.

## 3. Benchmark Construction

The benchmark generates synthetic near-duplicate images from selected source images.

- Number of source identities: 300
- Duplicate generation probability: 0.7
- Random seed: 42
- Image format: RGB

Each source image and its generated duplicate copies are assigned to the same data split to prevent identity leakage.

### Data Splits

| Split | Ratio |
|---|---:|
| Training | 20% |
| Validation | 40% |
| Testing | 40% |

The validation split is used for similarity-threshold tuning, while the test split is reserved for final evaluation.

## 4. Distortion Regimes

The benchmark contains three evaluation regimes.

### A_easy – Mild Distortions
- Mild JPEG compression
- Mild brightness adjustment

### B_severe – Severe Distortions
- Gaussian blur
- Noise
- JPEG compression
- Brightness changes
- Cropping
- Rotation
- Aspect-ratio changes

### C_unseen – Unseen Distortions
- Watermark insertion
- Image occlusion
- Compound distortions

The unseen regime is reserved for evaluating generalization to distortion types excluded from threshold tuning.

## 5. Methods Evaluated

The notebook includes the following image similarity approaches:

- Perceptual Hashing (pHash)
- Difference Hashing (dHash)
- Structural Similarity Index (SSIM)
- ResNet50-based image features
- DINOv2-based Vision Transformer features
- Adaptive feature fusion
- Distortion-conditioned rule-based baseline

## 6. Repository Structure

```text
DRIDF-Bench/
│
├── README.md
├── LICENSE
├── .gitignore
│
└── dridf_part1_2_3_dataset_and_distortions.ipynb
```

## 7. Requirements

The notebook uses Python and the following libraries:

- PyTorch
- torchvision
- Transformers
- Pillow
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- scikit-image
- ImageHash
- FAISS
- SciPy
- tqdm

## 8. Execution Instructions

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Execute the cells sequentially.
3. The CIFAR-10 training dataset is downloaded automatically.
4. The benchmark is generated using the specified source-image selection and distortion configurations.
5. Execute the evaluation cells to generate similarity scores, evaluation tables and visualizations.

A GPU is recommended for the deep feature extraction experiments.

## 9. Reproducibility

The benchmark construction uses a fixed global seed of 42 and identity-level data splitting.

The source images and their corresponding generated duplicates are kept within the same split to avoid identity leakage.

## 10. Data Availability

The original CIFAR-10 dataset is publicly available from the University of Toronto. DRIDF-Bench is generated programmatically from selected CIFAR-10 training images using the distortion-generation procedures provided in this repository.

The repository provides the implementation and benchmark-generation procedure. The complete generated image collection is not currently distributed as a separate downloadable dataset.

## 11. License

The source code in this repository is distributed under the MIT License. The original CIFAR-10 dataset remains subject to its own terms.

## 12. Citation

If you use DRIDF-Bench, please cite the associated research publication once it is published.

**Repository:** https://github.com/Pratheeba-15/DRIDF-Bench
