# AIML-Flower_Classification_TFLite
On-Device Flower Image Classification using MobileNetV2 Transfer Learning and TensorFlow Lite (AICTE-EduSkills AI-ML Internship).

# On-Device Flower Image Classification using TensorFlow Lite

Capstone project completed for the **AICTE–EduSkills Google AI-ML Virtual Internship**.

## Overview
- **Architecture:** Transfer Learning with pre-trained `MobileNetV2` + custom classification head
- **Dataset:** TensorFlow Flowers (`tf_flowers` — 5 classes: dandelion, daisy, tulips, sunflowers, roses)
- **Test Accuracy:** **91.28%** (5 epochs)
- **Edge Deployment:** Quantized to `model.tflite` with `labels.txt` for mobile/edge inference

## Repository Contents
- `Flower_Classifier_Capstone.ipynb` — Complete Google Colab training, evaluation, and TFLite export notebook
- `model.tflite` — Quantized TensorFlow Lite model ready for Android/iOS integration
- `labels.txt` — Class label mapping file
- `AIML_Capstone_Project_Report_Y24CM034.pdf` — Full project documentation and experimental results
