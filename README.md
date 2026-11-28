# LGG Brain MRI Tumor Segmentation Using U-Net

## Overview
This project focuses on automated segmentation of Low-Grade Glioma (LGG) tumors from brain MRI scans using deep learning. A U-Net architecture implemented with PyTorch is used to identify and segment tumor regions from medical images.

The goal is to assist medical image analysis by accurately identifying tumor regions and visualizing segmentation results.

## Features
- Brain MRI tumor segmentation using deep learning.
- U-Net architecture for pixel-level segmentation.
- Implemented using PyTorch.
- MRI image preprocessing and mask handling.
- Model training, validation, and testing.
- Visualization of predicted segmentation masks.
- Performance evaluation using the Dice Similarity Coefficient.

## Model Architecture
The project uses **U-Net**, a convolutional neural network architecture widely used for biomedical image segmentation.

U-Net consists of:
- **Encoder (Contracting Path):** Extracts features from MRI images.
- **Bottleneck:** Captures high-level semantic information.
- **Decoder (Expanding Path):** Reconstructs spatial information to generate segmentation masks.
- **Skip Connections:** Preserve fine-grained spatial details and improve segmentation quality.

## Dataset
The project uses brain MRI images containing Low-Grade Glioma (LGG) tumor regions and corresponding segmentation masks.

The dataset is used to train and evaluate the model for pixel-wise tumor segmentation.

> Dataset files are not included in this repository. Please ensure you have the appropriate access and permissions before downloading or using the dataset.

## Technologies Used
- Python
- PyTorch
- NumPy
- OpenCV
- Matplotlib
- Jupyter Notebook

## Evaluation Metric
The model is evaluated using the **Dice Similarity Coefficient (DSC)**, which measures the overlap between the predicted segmentation and the ground-truth mask.

**Test Dice Score: 85.17%**

## Results
The trained U-Net model achieves a test Dice score of **85.17%**, demonstrating its ability to segment LGG tumor regions from brain MRI scans.

Predicted masks can be visualized and compared with ground-truth masks to assess segmentation performance.

## Project Structure
```text
lgg-brain-mri-segmentation/
│
├── Untitled70 (1).ipynb   # Main notebook
├── README.md                # Project documentation
└── dataset/                 # MRI images and masks (not included)
```

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YourUsername/lgg-brain-mri-segmentation.git
cd lgg-brain-mri-segmentation
```

### 2. Install dependencies
```bash
pip install torch torchvision numpy opencv-python matplotlib jupyter
```

### 3. Open the notebook
```bash
jupyter notebook
```

Open the main notebook and execute the cells to perform preprocessing, model training, evaluation, and visualization.

## Future Improvements
- Improve segmentation accuracy through hyperparameter tuning.
- Implement data augmentation techniques.
- Experiment with different U-Net variants.
- Explore transfer learning and advanced segmentation architectures.
- Develop a user-friendly interface for MRI tumor segmentation.

## Disclaimer
This project is intended for educational and research purposes only. It is not a substitute for professional medical diagnosis or clinical decision-making.

## Author
**Your Name**

Feel free to connect with me on GitHub for feedback, collaboration, and discussion.
