Abstract

Waste management is a growing challenge for modern cities. Improper segregation of biodegradable, recyclable, and hazardous waste leads to environmental and health problems. This project, EcoVision, develops an AI-based waste classification system using deep learning and computer vision. A MobileNetV2 transfer learning model was trained on a dataset of waste images and deployed through a Streamlit app for real-time classification. The system classifies images into three categories: Biodegradable, Recyclable, and Hazardous, achieving promising accuracy. Future improvements include larger datasets, more classes, and integration with IoT-enabled smart bins.

1. Introduction

The rapid increase in waste generation has become a serious environmental concern. Effective waste segregation is crucial for recycling and sustainable waste management. Manual segregation is time-consuming and unsafe for workers. Artificial Intelligence (AI) and Computer Vision offer automated, scalable, and efficient solutions.

Objectives of this project:

Build a deep learning model for waste classification.

Use transfer learning (MobileNetV2) for efficiency.

Deploy an easy-to-use Streamlit app.

2. Literature Review

TrashNet Dataset (2017) – Introduced a benchmark dataset for waste classification.

MobileNetV2 (2018) – Lightweight CNN model optimized for real-time applications.

Prior research shows that transfer learning improves performance even with small datasets.

3. Dataset

We used a reorganized version of the TrashNet dataset containing three categories:

Biodegradable

Recyclable

Hazardous

Preprocessing steps:

Images resized to 224×224 pixels

Normalized pixel values to [0,1]

Split: 80% training, 20% validation

📌 Insert Figure 1: Sample dataset images (3–6 examples from each category)

4. System Workflow

The system follows these steps:

User uploads an image.

Preprocessing (resize, normalize).

MobileNetV2 extracts features.

Dense layers classify into 3 categories.

Streamlit app shows prediction + confidence.

📌 Insert Figure 2: Workflow Diagram (EcoVision_Workflow_Simple.png)

5. Entity–Relationship Diagram (ERD)

The ERD defines how data is stored in the system.

One User can upload many WasteImages.

Each WasteImage belongs to one Category.

📌 Insert Figure 3: ERD Diagram (EcoVision_ERD_Simple.png)

6. Model Development

Base model: MobileNetV2 pretrained on ImageNet

Added layers: GlobalAveragePooling → Dense(128, ReLU) → Dense(3, Softmax)

Optimizer: Adam

Loss: Categorical crossentropy

Metric: Accuracy

7. Training and Results

Training epochs: 5–10

Batch size: 8

Validation split: 20%

📌 Insert Figure 4: Training Accuracy and Loss Plot

Results:

Training accuracy: ~90%

Validation accuracy: ~85%

Model saved as waste_classifier.h5

8. Streamlit Application

The Streamlit app provides a user-friendly interface:

Upload an image

View predicted category & confidence

Get disposal suggestion

📌 Insert Figure 5: Screenshot of Streamlit app running locally

9. Discussion & Limitations

Strengths: Lightweight model, real-time predictions, user-friendly interface.

Limitations: Small dataset, limited to 3 categories, may misclassify unusual waste items.

10. Conclusion & Future Work

EcoVision demonstrates the potential of AI in sustainable waste management. By classifying waste automatically, it reduces human error and supports recycling initiatives.

Future Enhancements:

Add more waste categories

Use larger and diverse datasets

Deploy in smart bins with IoT sensors

On-device inference for mobile use
