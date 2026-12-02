# Brain Tumour Detection Using Deep Learning

A Deep Learning-based Brain Tumour Detection System that uses **VGG16 Transfer Learning and Convolutional Neural Networks (CNNs)** to classify brain MRI images into different tumour categories. The project also provides a Flask-based web application where users can upload MRI scans and receive model predictions with confidence scores.

## Overview

Brain tumour detection through MRI scans is an important application of medical image analysis. This project applies deep learning and transfer learning to automate the classification of brain MRI images.

The system uses a pre-trained VGG16 architecture to extract image features and classify MRI scans into four categories:

- **Glioma** – Identifies MRI images associated with glioma tumours.
- **Meningioma** – Identifies MRI images associated with meningioma tumours.
- **Pituitary** – Identifies MRI images associated with pituitary tumours.
- **No Tumour** – Identifies MRI images without a detected tumour.

## Key Features

- Deep learning-based MRI image classification.
- VGG16-based transfer learning using ImageNet weights.
- Fine-tuning of selected VGG16 layers.
- Image preprocessing and normalization.
- Four-class tumour classification.
- Flask-based interactive web interface.
- MRI image upload and prediction.
- Confidence score visualization.
- Model training and evaluation using a Jupyter Notebook.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Model Architecture | VGG16 (Transfer Learning) |
| Image Processing | NumPy, Pillow |
| Machine Learning | Scikit-learn |
| Visualization | Matplotlib, Seaborn |
| Backend | Flask |
| Frontend | HTML, CSS, Bootstrap 5 |
| Development | Jupyter Notebook, Google Colab |

## Model Architecture

The project uses **VGG16**, a pre-trained convolutional neural network originally trained on ImageNet.

The architecture is adapted for brain MRI classification through transfer learning.

### Architecture Workflow

1. **Input Layer:** MRI images are resized to 128 × 128 pixels.
2. **VGG16 Base Model:** Extracts important visual features using pre-trained ImageNet weights.
3. **Fine-Tuning:** Selected final layers of VGG16 are made trainable.
4. **Flatten Layer:** Converts extracted feature maps into a one-dimensional representation.
5. **Dropout (0.3):** Helps reduce overfitting.
6. **Dense Layer:** 128 neurons with ReLU activation.
7. **Dropout (0.2):** Provides additional regularization.
8. **Output Layer:** Softmax activation predicts probabilities across four tumour categories.

### Training Configuration

| Parameter | Value |
|---|---|
| Model | VGG16 |
| Input Image Size | 128 × 128 × 3 |
| Pre-trained Weights | ImageNet |
| Optimizer | Adam |
| Learning Rate | 0.0001 |
| Loss Function | Sparse Categorical Crossentropy |
| Batch Size | 20 |
| Epochs | 5 |
| Output Classes | 4 |

## Project Structure

```text
Brain-Tumour-Detection/
│
├── brain_tumour_detection_using_deep_learning.ipynb
│
├── main.py
├── index.html
├── requirements.txt
│
├── models/
│   └── model.h5
│
├── uploads/
│
├── Te-gl_0015.jpg
├── Te-meTr_0001.jpg
├── Te-noTr_0004.jpg
└── Te-piTr_0003.jpg
```

**Note:** The `models/model.h5` file must be generated from the training notebook and placed in the `models/` directory. The Flask application expects this specific path. The HTML file should be placed inside Flask's `templates/` directory when running the application with the default Flask configuration.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sahilc497/Brain-Tumour-Detection.git

cd Brain-Tumour-Detection
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Prepare the Model

Run the Jupyter Notebook:

```bash
jupyter notebook brain_tumour_detection_using_deep_learning.ipynb
```

The notebook covers dataset loading, preprocessing, model construction, training, and evaluation.

After training, save the trained model as:

```text
models/model.h5
```

Create the required directory if it does not exist.

### 5. Prepare Flask Templates

Create the following directory structure:

```text
templates/
└── index.html
```

Place the existing `index.html` inside the `templates/` directory.

### 6. Run the Application

```bash
python main.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:5000/
```

## Model Evaluation

The training notebook includes evaluation using:

- Training accuracy and loss visualization.
- Classification report.
- Confusion matrix.
- Multi-class ROC curve analysis.

These evaluation methods help assess the classification performance of the trained model across the four categories.

## Web Application Workflow

1. Open the Brain Tumour Detection web application.
2. Upload a brain MRI image.
3. The uploaded image is resized to 128 × 128 pixels.
4. Pixel values are normalized.
5. The trained VGG16-based model processes the image.
6. The application displays the predicted tumour category and confidence score.

## Future Improvements

- Integrate Grad-CAM for visual model explainability.
- Improve model performance through hyperparameter optimization.
- Explore EfficientNet and ResNet architectures.
- Add MRI image segmentation for tumour localization.
- Improve the user interface and prediction dashboard.
- Deploy the application using a cloud platform.

## Disclaimer

This project is developed for educational and research purposes only. Its predictions are not intended to replace professional medical diagnosis, radiological assessment, or clinical decision-making.

## Author

**Sahil Chavan**

GitHub: [@sahilc497](https://github.com/sahilc497)

Project Repository: [Brain-Tumour-Detection](https://github.com/sahilc497/Brain-Tumour-Detection)

---

If you find this project useful, consider giving the repository a star!
