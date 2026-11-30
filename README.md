# Solar Panel Defect Classification using Deep Learning

## Project Overview

This project focuses on classifying solar panel images using Deep Learning and Convolutional Neural Networks (CNNs).

The objective is to develop an image classification model that can identify different categories of solar panel conditions by learning visual patterns from images.

Multiple CNN architectures and transfer learning approaches are implemented and evaluated to identify the model with the best classification performance.

## Objectives

- Develop a baseline CNN model for solar panel image classification.
- Improve model performance through hyperparameter tuning.
- Experiment with different data augmentation techniques.
- Handle class imbalance using class weighting and targeted augmentation.
- Apply transfer learning using pretrained models.
- Compare models using accuracy, macro F1-score and confusion matrices.

## Technologies Used

- **Programming Language:** Python
- **Deep Learning:** TensorFlow, Keras
- **Machine Learning:** Scikit-learn
- **Data Processing:** NumPy, Pandas
- **Visualization:** Matplotlib, Seaborn
- **Hyperparameter Tuning:** Keras Tuner
- **Environment:** Google Colab

## Project Workflow

### 1. Data Preparation
- Extracted the image dataset from a ZIP file.
- Organized images into class-based directories.
- Resized images to 224 × 224 pixels.
- Split the dataset into training, validation and testing sets using stratified sampling.

### 2. Baseline CNN Model
- Built a basic CNN architecture using convolutional and max-pooling layers.
- Experimented with different training epochs.
- Evaluated initial classification performance.

### 3. Hyperparameter Tuning
- Applied Keras Tuner using Hyperband and Bayesian Optimization.
- Experimented with convolutional blocks, filter sizes, dropout rates, dense units and learning rates.

### 4. Data Augmentation
- Applied random flipping, rotation, zoom, contrast and brightness transformations.
- Experimented with targeted augmentation to address class imbalance.
- Compared the effects of different augmentation strategies.

### 5. Transfer Learning
Implemented two pretrained architectures:
- **MobileNetV2**
- **EfficientNetB0**

Used a two-phase training approach:
- Training the classification head while keeping the pretrained base frozen.
- Fine-tuning selected layers of the pretrained network using a lower learning rate.

### 6. Model Evaluation
Models were evaluated using:
- Accuracy
- Macro F1-score
- Classification report
- Confusion matrix

## Model Performance

The following results were obtained on the test dataset:

| Model | Accuracy | Macro F1-score |
|---|---:|---:|
| Basic CNN (10 epochs) | 58.78% | 57.41% |
| Basic CNN (20 epochs) | 65.65% | 64.66% |
| Tuned CNN (No Augmentation) | 71.76% | 70.00% |
| Tuned CNN + Augmentation | 70.99% | 69.32% |
| Tuned CNN + Targeted Augmentation | 67.18% | 65.30% |
| MobileNetV2 | **77.86%** | **78.46%** |
| EfficientNetB0 | 75.57% | 75.47% |

**Best Performing Model: MobileNetV2**

MobileNetV2 achieved the highest test accuracy and macro F1-score among the evaluated models.

## Dataset

The dataset used in this project contains images of different solar panel conditions and is used for training, validation and testing the deep learning models.

**Download Dataset:** [Solar Panel Dataset (Google Drive)](https://drive.google.com/file/d/1a19QzB5SuRHECr18uAMHE56N9W12oM1k/view?usp=drive_link)

### Dataset Instructions
1. Download the ZIP file using the Google Drive link above.
2. Extract the ZIP file.
3. Update the dataset path in the notebook according to your local directory.
4. Run the notebook cells sequentially.

## Repository Structure

```text
solar_panel/
│
├── solar_p.ipynb
├── README.md
```

*The dataset is not included in this repository and needs to be downloaded or added separately.*

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/Avani04m/solar_panel.git
```

2. Install the required libraries:

```bash
pip install tensorflow keras-tuner scikit-learn numpy pandas matplotlib seaborn
```

3. Open the notebook in Google Colab or Jupyter Notebook.

4. Upload or mount the dataset and update the dataset path in the notebook.

5. Run the notebook cells sequentially to train and evaluate the models.

## Conclusion

This project explores different approaches to solar panel image classification, starting from a basic CNN and progressing towards hyperparameter optimization, data augmentation and transfer learning.

The experiments demonstrate the benefits of pretrained architectures, with MobileNetV2 achieving the best overall performance among the tested models.

The project provides practical experience in image classification, deep learning model development, data preprocessing, model optimization and performance evaluation.
