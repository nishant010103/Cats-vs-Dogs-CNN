# Cats vs Dogs Image Classification using CNN

## Project Overview
This project implements a Deep Learning-based image classification system using a Convolutional Neural Network (CNN) to distinguish between cats and dogs.

The model is developed using TensorFlow and Keras. It learns visual patterns and features from images to classify them into two categories: Cat and Dog.

## Objectives
- Build an image classification model using CNN.
- Perform image preprocessing and normalization.
- Train and validate the model using TensorFlow.
- Evaluate performance using accuracy, precision, recall, F1-score and a confusion matrix.
- Predict whether a custom image contains a cat or a dog.
- Generate predictions for unseen test images.

## Technologies & Tools
- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- PIL (Pillow)

## Dataset Information
The project uses a Cats vs Dogs image dataset containing:

| Dataset | Images |
|---|---:|
| Training | 1,000 |
| Validation | 200 |
| Test | 100 |
| **Total** | **1,300** |

Dataset source: [Zenodo – Dogs vs Cats Subset](https://zenodo.org/records/10997322)

Note: The test folder contains images without corresponding ground-truth labels. Therefore, test predictions are generated, while quantitative evaluation is performed on the labeled validation dataset.

## Model Architecture
The CNN model consists of:

1. Input Layer – 150 × 150 RGB images
2. Convolutional Layer – 32 filters
3. Max Pooling Layer
4. Convolutional Layer – 64 filters
5. Max Pooling Layer
6. Convolutional Layer – 128 filters
7. Max Pooling Layer
8. Flatten Layer
9. Dense Layer – 128 neurons
10. Dropout Layer – 0.5
11. Output Layer – Sigmoid activation

## Project Workflow
1. Dataset loading and exploration
2. Image resizing and preprocessing
3. Image normalization
4. Label encoding
5. TensorFlow data pipeline creation
6. CNN model development
7. Model compilation and training
8. Validation and performance evaluation
9. Confusion matrix and classification report
10. Custom image prediction
11. Batch prediction on test images
12. Model and prediction result saving

## Model Evaluation
The model is evaluated using:
- Accuracy
- Loss
- Precision
- Recall
- F1-Score
- Confusion Matrix

Evaluation is performed on the labeled validation dataset.

## Project Outputs
- `cats_vs_dogs_cnn.keras` – Trained CNN model
- `test_predictions.csv` – Predictions for test images
- Accuracy and loss visualization
- Confusion matrix
- Classification report

## Installation

Clone the repository:

```bash
git clone https://github.com/nishant010103/Cats-vs-Dogs-CNN.git
cd Cats-vs-Dogs-CNN
```

Install dependencies:

```bash
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn pillow jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Cats_vs_Dogs_CNN.ipynb` and run the notebook cells in order.

## Future Improvements
- Increase dataset size.
- Apply data augmentation.
- Experiment with deeper CNN architectures.
- Implement transfer learning using MobileNetV2.
- Build a web application for real-time image classification.

## Author
**Nishant**

GitHub: [nishant010103](https://github.com/nishant010103)

---

If you find this project useful, consider giving the repository a star!
