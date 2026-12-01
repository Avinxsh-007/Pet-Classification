# Pet Classification Using Deep Learning

## Project Overview
Pet Classification is a deep learning project that classifies images of different cat and dog breeds using Python and TensorFlow.

The project uses transfer learning with the pretrained **EfficientNetB0** architecture to identify 23 different pet classes.

## Project Highlights
- Classification of 23 pet classes.
- Image preprocessing and data augmentation.
- Transfer learning using EfficientNetB0.
- Fine-tuning for improved model performance.
- Confusion matrix and classification report.
- Individual image prediction with confidence scores.

## Technologies Used
- Python
- TensorFlow and Keras
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn
- Jupyter Notebook

## Model Architecture
The project uses EfficientNetB0 with ImageNet pretrained weights.

Additional layers include:
- Dropout
- Dense layer (512 neurons)
- Batch Normalization
- Softmax output layer

## Dataset
- Total images: 3,881
- Number of classes: 23
- Training images: 3,105
- Validation images: 776
- Image size: 224 × 224

## Results
**Validation Accuracy: 90.72%**

The model was evaluated using validation accuracy, loss, a confusion matrix, and a classification report.

## How to Run
1. Clone this repository.
2. Install the required Python libraries.
3. Download and arrange the dataset in the `images` directory.
4. Open the notebook using Jupyter Notebook.
5. Run the cells sequentially.

## Author
Bandaru Gnana Surya Avinash

Project: Pet Classification Using Deep Learning
