# Development of a Non-Invasive Stress Detection Model based on Dual-Stream CNN using Grayscale and Thermal Facial Images of Human

## Overview

This repository contains the implementation of a non-invasive stress detection model based on a Dual-Stream Convolutional Neural Network (CNN).

The proposed model utilizes two facial modalities:
- Grayscale facial images for extracting facial expression features.
- Thermal facial images for analyzing facial temperature distribution (not the exact temperature).

The two streams are combined to classify stress levels based on facial visual information with levels of high, medium, and low.

## Dataset

The dataset used is from Kaggle, consists of two modalities which are **grayscale facial images** that is used to extract facial expression-related features, while **thermal facial images** are used to capture physiological changes related to stress responses that isn't seen by blind sight.

Here are the dataset structure (unprocessed) originally from the source:

Dataset_Skripsi/

├── Emotion YOLO_Augmentation/

│   ├── Datasets/

│   │   ├── Ther (Thermal images)/

│   │   │   ├── test

│   │   │   ├── train

│   │   │   └──valid

│   │   ├── Vi (Grayscale images)/

│   │   │   ├── test

│   │   │   ├── train

│   │   │   └── valid

│   └──Thong ke data Emotions (Excel Sheets)/

## Dependencies

The model was developed using Python 3.10.

Required libraries:

- TensorFlow / Keras
- NumPy
- OpenCV
- Matplotlib
- Scikit-learn
- Pandas
- Pillow

Install dependencies using:

```bash
pip install tensorflow numpy opencv-python matplotlib scikit-learn pandas pillow
```

## Usage

This thesis specifically used a software called Anacoda Navigator, where the main scripts for all stream are run on a cloud environment which is Jupyter Notebook.
Here's the detailed step to create the environment until you can run the script for this thesis.

1. Get Anaconda Navigator (https://www.anaconda.com/products/navigator)
2. Open the Anaconda Prompt from the app and create environment by using this command (don't use the [] parentheses)

```bash
conda create --name [environment name] python=3.10
```
3. Activate the environment

```bash
conda activate [environment name]
```
4. Install kernel utility

```bash
conda install ipykernel
```
5. Register the environment to Jupyter

```bash
python -m ipykernel install --user --name=[environment name] --display-name "Python (environment name)"
```
6. Once the environment is registered, reopen the Anaconda Prompt and use this two command to open the Jupyter Notebook

```bash
conda activate [environment name]
jupyter notebook
```
7. Create a new notebook and run the scripts for this thesis
