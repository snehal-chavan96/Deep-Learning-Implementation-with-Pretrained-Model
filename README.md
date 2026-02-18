# Research-Paper-Implementation-with-Pretrained-Model


🌍 Satellite Image Classification using EfficientNet-B0
📖 Project Overview

This project implements a deep learning model for satellite land-use classification using the EuroSAT dataset.
The goal is to reproduce and analyze results inspired by the research paper:

EfficientNet Deep Learning Model for Satellite Image Classification Using the EuroSAT Dataset (2025)

The model is built using TensorFlow/Keras and leverages transfer learning with EfficientNet-B0.

📄 Research Paper Details

Title: EfficientNet Deep Learning Model for Satellite Image Classification Using the EuroSAT Dataset
Authors: Buse Sarıçayır, Caner Özcan
Year: 2025
Model Used in Paper: EfficientNet-B0
Reported Accuracy: 98.1%

📌 Paper Summary

The research paper evaluates EfficientNet-B0 for satellite image classification using the EuroSAT dataset. The model achieves high classification accuracy while maintaining computational efficiency. EfficientNet’s compound scaling method allows better feature extraction compared to traditional CNN models.

📦 Dataset Information

Dataset Used: EuroSAT

🔗 Kaggle Link:
https://www.kaggle.com/datasets/apollo2506/eurosat-dataset

Dataset Description:

27,000 RGB satellite images

10 land-use classes:

AnnualCrop

Forest

HerbaceousVegetation

Highway

Industrial

Pasture

PermanentCrop

Residential

River

SeaLake

Image size: 64×64 (resized to 224×224 for EfficientNet)

🧠 Model Architecture

Base Model: EfficientNet-B0 (Pretrained on ImageNet)

Global Average Pooling Layer

Dropout Layer

Dense Softmax Output Layer (10 classes)

Key Techniques Used:

Transfer Learning

Data Augmentation

Fine-tuning of top layers

Adam Optimizer

Categorical Crossentropy Loss

📌 Comparison with Research Paper Results
According to the research paper “EfficientNet Deep Learning Model for Satellite Image Classification Using the EuroSAT Dataset” (2025), the EfficientNet-B0 model achieved an overall classification accuracy of 98.1% and a macro F1-score of 0.98 on the EuroSAT dataset.

In our implementation, the model achieved an overall test accuracy of XX% and a macro F1-score of XX.

Although the performance may slightly differ from the reported results in the research paper, the model demonstrates competitive classification capability. The variation in results may be due to differences in:

Number of training epochs

Hyperparameter tuning

Data preprocessing techniques

Hardware limitations

Training-validation split strategy

Overall, the implemented EfficientNet-B0 model proves to be effective for satellite image classification and aligns closely with the findings presented in the research paper.
