# Bharatanatyam Mudra Recognition Using Deep Learning

A deep learning project that classifies **49 Bharatanatyam hand gestures (Mudras)** from images using Convolutional Neural Networks and transfer learning.

The project explores different deep learning architectures and compares their performance to identify the most effective model for Mudra recognition.

## Project Overview

Bharatanatyam is a classical Indian dance form that uses hand gestures, known as Mudras, to communicate meaning and expression.

This project aims to build an image classification system that can recognize different Bharatanatyam Mudras using deep learning techniques.

## Dataset

- **Dataset:** [Bharatanatyam Mudra Dataset – Kaggle](https://www.kaggle.com/datasets/krithi9977/bharatanatyam-mudra-dataset-balanced)
- **Number of classes:** 49
- **Total images:** 37,299
- **Image size:** 160 × 160 pixels
- **Training images:** 26,134
- **Validation images:** 5,564
- **Testing images:** 5,601

The dataset was divided into training, validation, and testing sets using group-aware splitting to reduce data leakage.

## Sample Mudra Images

![Sample Mudra Images](images/sample_mudras.png)

## Class Distribution

![Class Distribution](images/class_distribution.png)

## Models Implemented

The following architectures were implemented and evaluated:

1. Custom CNN – Initial model trained for 8 epochs.
2. Custom CNN – Extended training for 20 epochs.
3. MobileNetV2 – Transfer learning approach.
4. EfficientNetB0 – Transfer learning and fine-tuning.

## Model Performance Comparison

The models were compared using validation accuracy and Macro F1-score.

![Model Comparison](images/model_comparison.png)

| Model | Validation Accuracy | Macro F1-Score |
|---|---:|---:|
| Custom CNN (8 Epochs) | 85.87% | 63.71% |
| Custom CNN (20 Epochs) | 92.94% | 78.48% |
| MobileNetV2 | 93.40% | 83.51% |
| EfficientNetB0 | **94.82%** | **86.32%** |

EfficientNetB0 achieved the best validation performance among the evaluated models.

## EfficientNetB0 Training

The following graph shows the training and validation accuracy and loss during EfficientNetB0 training.

![EfficientNetB0 Training](images/efficientnet_training.png)

## Prediction Results

Example Mudra predictions with confidence scores.

![Prediction Results](images/prediction_results.png)

*Note: Prediction examples are illustrative outputs from an earlier notebook run.*

## Final Test Results

The final EfficientNetB0 model achieved the following test-set performance:

| Metric | Score |
|---|---:|
| Test Accuracy | **94.54%** |
| Macro F1-Score | **85.21%** |
| Test Loss | 0.2002 |

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

1. Dataset loading and exploration.
2. Image preprocessing and resizing.
3. Data augmentation.
4. Training and evaluation of a custom CNN.
5. Transfer learning using MobileNetV2 and EfficientNetB0.
6. EfficientNetB0 fine-tuning.
7. Model comparison using classification metrics.
8. Final test-set evaluation and prediction visualization.

## Future Improvements

- Improve generalization across different dancers and lighting conditions.
- Expand the dataset with more diverse Mudra images.
- Experiment with additional deep learning architectures.
- Develop an interactive application for real-time Mudra recognition.

## Repository Contents

```text
bharatanatyam-mudra-recognition/
│
├── bharatanatyam_mudra_1.ipynb
├── requirements.txt
├── README.md
│
└── images/
    ├── sample_mudras.png
    ├── class_distribution.png
    ├── model_comparison.png
    ├── efficientnet_training.png
    └── prediction_results.png
```
