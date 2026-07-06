# Underwater Object Detection Research

This repository contains a research project focused on underwater object detection. It brings together multiple marine-image datasets, several preprocessed dataset variants, training and inference notebooks, and the trained weights produced during experimentation.

The goal of the project is to compare how different object detection approaches behave on underwater imagery, especially across datasets such as RUOD, DUO, and URPC2020, and across different preprocessing strategies such as CLAHE, bilateral filtering, and Gaussian filtering.

## What This Project Does

This project is organized to support the full experimentation workflow for underwater object detection:

- dataset exploration and preparation
- conversion between annotation formats
- creation of preprocessed dataset variants
- model training and resuming training runs
- inference and evaluation on trained models
- comparison between YOLO-based models and RT-DETR-based models

The repository includes multiple trained model folders, so it can be used both as a research archive and as a reproducible starting point for future experiments.

## Main Datasets

The repository contains the following dataset groups:

- `DUO` - underwater object detection dataset used for exploration and experimentation. Source: [DUO](https://github.com/chongweiliu/DUO)
- `RUOD` - raw or original dataset variant. Source: [RUOD](https://github.com/xiaoDetection/RUOD?tab=readme-ov-file)
- `RUOD_YOLO` - YOLO-formatted dataset
- `RUOD_YOLO_CLAHE` - YOLO-formatted dataset with CLAHE preprocessing
- `RUOD_YOLO_CLAHE_BILATERAL` - YOLO-formatted dataset with CLAHE + bilateral filtering
- `RUOD_YOLO_CLAHE_GAUSSIAN` - YOLO-formatted dataset with CLAHE + Gaussian filtering
- `URPC2020` - another underwater detection dataset used for exploration. Source: [URPC](https://openi.pcl.ac.cn/OpenOrcinus_orca)

At the root of the repository you will also find `data_local.yaml` and `data_colab.yaml`, which define the dataset paths for local use and Google Colab use respectively.

## Trained Models

The `Models/` folder stores training outputs and weights. The main runs included here are:

- YOLO models trained on RUOD and its preprocessing variants
- RT-DETR models trained on RUOD and its preprocessing variants

Each model folder typically contains the final training weights under `weights/best.pt` and `weights/last.pt`.

The Models weights have been compressed into a separate folder called `Models-Weights` and uploaded to Google Drive. You can download them from here:

- [Models-Weights folder](https://drive.google.com/file/d/10nYcrLjzrXSgkffPw9Lij-g5BKYd8cWj/view?usp=sharing)

## Scripts and Notebooks

The `Scripts/` folder contains the notebooks used throughout the research workflow:

### `Scripts/Exploration/`

Notebook-based exploration of each dataset and preprocessing variant.

### `Scripts/Util/`

Utility notebooks for dataset preparation, including:

- extracting validation data from test data
- extracting categories
- creating preprocessed datasets
- converting COCO annotations to YOLO format

### `Scripts/Training/`

Training notebooks for running or resuming model training, both for YOLO and RT-DETR.

### `Scripts/Testing/`

Testing notebooks used to evaluate trained models.

### `Scripts/Inference/`

Inference notebooks for running predictions with the trained models.

## Repository Structure

```text
univalle-underwater-object-detection-research/
├── data_colab.yaml
├── data_local.yaml
├── info.txt
├── Datasets/
│   ├── DUO/
│   ├── RUOD/
│   ├── RUOD_YOLO/
│   ├── RUOD_YOLO_CLAHE/
│   ├── RUOD_YOLO_CLAHE_BILATERAL/
│   ├── RUOD_YOLO_CLAHE_GAUSSIAN/
│   └── URPC2020/
├── Models/
│   ├── model1_ruod_yolo_50epochs_train/
│   ├── model2_ruod_yolo_clahe_50epochs_train/
│   ├── model3_ruod_yolo_clahe_bilateral_50epochs_train/
│   ├── model4_ruod_yolo_clahe_gaussian_50epochs_train/
│   ├── model5_ruod_yolo_v26_50epochs_train/
│   ├── model6_ruod_rtdetr_50epochs_train/
│   ├── model7_ruod_rtdetr_clahe_50epochs_train/
│   ├── model8_ruod_rtdetr_clahe_bilateral_50epochs_train/
│   └── model9_ruod_rtdetr_clahe_gaussian_50epochs_train/
└── Scripts/
    ├── Exploration/
    ├── Inference/
    ├── Testing/
    ├── Training/
    └── Util/
```

## How To Navigate The Project

If you are opening the repository for the first time, this is the recommended path:

1. Start with `README.md` to understand the overall structure.
2. Open `info.txt` and the dataset YAML files if you want the class names and dataset split configuration.
3. Inspect `Scripts/Util/` if you want to understand how the datasets were prepared.
4. Inspect `Scripts/Training/` if you want to reproduce or resume training.
5. Inspect `Scripts/Testing/` and `Scripts/Inference/` to see how the trained models were evaluated and used.
6. Check `Models/` to find the saved weights for each experiment.

## Dataset Labels

The YOLO-formatted RUOD dataset uses 10 classes:

- holothurian
- echinus
- scallop
- starfish
- fish
- corals
- diver
- cuttlefish
- turtle
- jellyfish

## Notes

- This repository is notebook-driven, so most workflows are documented in `.ipynb` files.
- Some dataset paths are configured for local execution, while others are configured for Colab.
- The project is intended for experimentation and comparison, not only for a single final model.
