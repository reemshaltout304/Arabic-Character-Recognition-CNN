# Arabic Character Recognition using CNN

## Project Overview

This project explores image classification using a Convolutional Neural Network (CNN) built with TensorFlow and Keras.

The notebook uses an Arabic alphabet image dataset and implements a deep learning pipeline for image preprocessing, data augmentation, CNN architecture design, and model training.

The model is configured to classify images into 65 output classes.

**Note:** This repository contains an experimental implementation. The training and evaluation pipeline has known configuration issues that need to be addressed before its classification performance can be reliably assessed.

## Dataset

The notebook references a dataset named:

`Final_Arabic_Alpha_dataset`

The dataset is expected to contain image folders organized by class.

The notebook uses:
- A training directory for model training.
- A directory-based image generator for testing.
- 65 output classes in the CNN architecture.

The dataset is not included in this repository and must be obtained separately.

## Methodology

### 1. Image Preprocessing

The project uses TensorFlow Keras `ImageDataGenerator` to:
- Resize images to 128 × 128 pixels.
- Normalize pixel values to the range [0, 1].
- Load images in batches.
- Convert labels into categorical format.

### 2. Data Augmentation

The training image generator includes:
- Rotation.
- Width shifting.
- Height shifting.
- Shearing.
- Zooming.
- Horizontal flipping.

These transformations are intended to introduce image variation during training.

### 3. CNN Architecture

The Sequential CNN model consists of:

- Convolutional layer with 64 filters.
- Max Pooling layer.
- Convolutional layer with 128 filters.
- Max Pooling layer.
- Convolutional layer with 256 filters.
- Max Pooling layer.
- Flatten layer.
- Dropout layer with a rate of 0.3.
- Fully connected Dense layer with 256 neurons.
- Softmax output layer with 65 units.

### 4. Model Compilation

The model is compiled using:
- Optimizer: Adam.
- Loss function: Categorical Crossentropy.
- Evaluation metric: Accuracy.

### 5. Model Training

The notebook configures:
- Maximum training epochs: 50.
- Batch size: 64.
- Early Stopping callback monitoring validation loss.
- Patience: 5 epochs.

### 6. Prediction Workflow

The notebook includes an image prediction workflow using the test image generator.

It attempts to:
- Generate predictions for test images.
- Extract predicted class labels.
- Associate predictions with image identifiers.
- Export predictions to a CSV file.

The prediction export currently requires correction because the model output dimensions and test generator classes do not match.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Deep Learning
- Convolutional Neural Networks (CNN)
- Image Data Augmentation

## Project Structure

```text
Arabic-Character-Recognition-CNN/
│
├── NN_AI_PROJECT.ipynb
└── README.md
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/reemshaltout304/Arabic-Character-Recognition-CNN.git
```

2. Install the required packages:

```bash
pip install tensorflow numpy pandas
```

3. Download and extract the Arabic character image dataset.

4. Update the dataset paths in the notebook to match your environment.

5. Open the notebook using Google Colab or Jupyter Notebook.

6. Review the class structure and generator configuration before running the training and evaluation cells.

## Current Limitations

- The notebook contains a dataset extraction error in its saved execution output.
- The validation generator returns zero images because the validation split is not configured.
- The CNN output layer contains 65 units, while the test generator detects only 2 classes.
- The prediction export step fails because of the mismatch between the model output and test class labels.
- Early Stopping cannot monitor validation loss when no validation data is available.
- No reliable final test accuracy or validated classification performance is established by the current notebook.

## Future Improvements

- Correct the dataset extraction and directory configuration.
- Configure a proper training and validation split.
- Ensure consistent class labels across training, validation, and testing.
- Match the model output layer to the actual number of classes.
- Re-run training and evaluate the model using appropriate metrics.
- Generate a valid prediction CSV after resolving the class mismatch.

## Disclaimer

This project is an educational deep learning experiment. Its current implementation requires further debugging and evaluation before it can be considered a reliable image classification system.
