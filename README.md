# brain-tumor-classification_project
Brain Tumor Classification from MRI Images using CNN and Deep Learning.

# Brain Tumor Classification from MRI Images

A deep learning project that uses Convolutional Neural Networks (CNNs) to classify brain MRI images into two categories: **Tumor** and **No Tumor**.

## Project Overview

Brain tumor classification using MRI images is an important application of medical image analysis. This project explores the use of deep learning techniques, particularly CNNs, to identify patterns in MRI images and perform binary image classification.

The project includes image preprocessing, dataset preparation, CNN model development, training, validation, and performance evaluation.

## Objectives

- Develop a CNN-based brain MRI image classification model.
- Classify MRI images as Tumor or No Tumor.
- Evaluate model performance using standard classification metrics.
- Explore the application of deep learning in medical imaging.

## Technologies Used

- Python
- PyTorch
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Dataset

The dataset contains brain MRI images divided into two categories:

- `yes` – MRI images containing tumors.
- `no` – MRI images without tumors.

**Dataset distribution:**

| Category | Number of Images |
|---|---:|
| Tumor | 154 |
| No Tumor | 91 |
| **Total** | **245** |

The images are resized to 128 × 128 pixels and normalized before being passed to the CNN model.

## Model Architecture

A custom Convolutional Neural Network (CNN) is implemented using PyTorch.

The architecture consists of:

- Convolutional layers for feature extraction.
- Tanh activation functions.
- Average pooling layers for dimensionality reduction.
- Fully connected layers for classification.
- Sigmoid activation for binary classification.

## Dataset Splitting

The dataset is divided into three subsets using stratified sampling:

| Subset | Percentage | Images |
|---|---:|---:|
| Training | 70% | 171 |
| Validation | 15% | 37 |
| Testing | 15% | 37 |

Stratified sampling helps maintain the class distribution across the three subsets.

## Model Performance

The current custom CNN achieved the following results on the held-out test dataset:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 75.68% |
| Precision | 81.82% |
| Recall | 78.26% |
| F1-Score | 80.00% |

### Confusion Matrix

| | Predicted: No Tumor | Predicted: Tumor |
|---|---:|---:|
| Actual: No Tumor | 10 | 4 |
| Actual: Tumor | 5 | 18 |

These results represent a preliminary evaluation on a relatively small dataset.

## Project Structure

```text
brain-tumor-classification/
│
├── MRI-btd.ipynb
├── README.md
└── requirements.txt
```

## Installation and Usage

1. Clone the repository:

```bash
git clone https://github.com/Soumik-karmakar-code/brain-tumor-classification.git
```

2. Navigate to the project directory:

```bash
cd brain-tumor-classification
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook MRI-btd.ipynb
```

5. Run the notebook cells to execute preprocessing, training, validation, and evaluation.

## Future Improvements

- Experiment with pretrained CNN architectures such as ResNet18 and VGG16.
- Increase dataset size and diversity.
- Apply data augmentation techniques.
- Develop an image upload interface for predictions.
- Compare different CNN architectures using consistent evaluation metrics.

## Limitations

- The dataset contains a relatively small number of MRI images.
- Model performance may vary on images from different sources.
- The model is an academic prototype and is not intended for clinical diagnosis or medical decision-making.

## Author

**Soumik Karmakar**

GitHub: [@Soumik-karmakar-code](https://github.com/Soumik-karmakar-code)

---

*Academic project – Brain Tumor Classification from MRI Images using Deep Learning.*
