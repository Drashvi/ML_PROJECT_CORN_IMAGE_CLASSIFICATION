# Corn Image Classification using Convolutional Neural Networks (CNN)

This project implements a deep learning–based image classification system to classify different categories of corn images using a **Convolutional Neural Network (CNN)**.  
The system performs **data loading, preprocessing, model training, internal evaluation, external testing, and visualization** using industry-standard metrics.

---

## Project Overview

Manual classification of agricultural images is time-consuming and prone to errors.  
This project automates the classification process by leveraging **deep learning** to accurately identify corn image classes.

### Objectives
- Build a CNN model from scratch  
- Classify corn images into multiple categories  
- Evaluate performance using internal and external datasets  
- Visualize results for better interpretability  

---

## CNN Model Architecture

The CNN architecture consists of the following layers:

- Input Layer: `128 × 128 × 3`
- Convolution Layer: 32 filters, `3 × 3` kernel, ReLU activation
- Max Pooling Layer: `2 × 2`
- Convolution Layer: 64 filters, `3 × 3` kernel, ReLU activation
- Max Pooling Layer: `2 × 2`
- Convolution Layer: 128 filters, `3 × 3` kernel, ReLU activation
- Max Pooling Layer: `2 × 2`
- Flatten Layer
- Dense Layer: 128 neurons, ReLU activation
- Dropout Layer: 0.5
- Output Layer: Softmax activation for multi-class classification

---

## Dataset Structure

The dataset should be organized in the following directory structure:

Corn Image Classification/  
│  
├── train/  
│   ├── class_1/  
│   ├── class_2/  
│   ├── class_3/  
│   └── ...  
│  
└── test/  
    ├── class_1/  
    ├── class_2/  
    ├── class_3/  
    └── ...  

Each class directory must contain the corresponding image samples.

---

## Configuration Parameters

The following configuration parameters can be modified in the Python script:

IMG_SIZE = 128  
BATCH_SIZE = 32  
EPOCHS = 15  

Dataset paths:

DATA_DIR = "path_to_training_dataset"  
TEST_DIR = "path_to_external_test_dataset"  

---

## Data Preprocessing Steps

- Images are resized to `128 × 128`
- Color space conversion from BGR to RGB
- Pixel value normalization to the range `0–1`
- One-hot encoding of class labels
- Dataset is split into:
  - 80% Training data
  - 20% Internal testing data

---

## How to Run the Project

### Step 1: Install Required Libraries

pip install numpy opencv-python matplotlib seaborn scikit-learn tensorflow

### Step 2: Run the Script

python corn_image_classification.py

---

## Model Evaluation Metrics

The model performance is evaluated using the following metrics:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss
- Classification Report (Precision, Recall, F1-score)
- Confusion Matrix for internal testing
- Confusion Matrix for external testing
- Multi-class ROC–AUC curves
- Random image prediction visualization

---

## Testing Strategy

### Internal Testing

- Performed using an 80–20 split of the training dataset

### External Testing

- Conducted on a separate test dataset
- Used to validate real-world model generalization

---

## Visual Outputs Generated

The script automatically generates:

- Accuracy vs Epoch graph
- Loss vs Epoch graph
- Confusion Matrix heatmaps
- ROC–AUC curves for each class
- Random sample predictions with true and predicted labels

---

## Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Key Features

- End-to-end CNN-based image classification pipeline
- Robust image preprocessing and normalization
- Multi-class ROC–AUC evaluation
- Internal and external dataset validation
- Clean, modular, and well-structured implementation

---

## License

This project is intended strictly for educational and academic purposes.  
Users are free to modify and extend the code for learning and research.

---

## Acknowledgment

This project was developed as part of a Machine learning image classification (i.e , Course Project) study using Convolutional Neural Networks (CNNs).
