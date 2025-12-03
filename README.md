# Distinguishing Parkinson's, Alzheimer's, and Healthy Individuals: A CNN Approach

A deep learning project that uses Convolutional Neural Networks (CNNs) to classify MRI brain images into three categories: Parkinson's Disease (PD), Alzheimer's Disease (AD), and healthy controls.

##  Overview

Neurodegenerative disorders such as Parkinson's disease and Alzheimer's disease are challenging to diagnose, especially in early stages. This project leverages state-of-the-art CNN architectures to automate and enhance the diagnostic process using MRI imaging data.

**Key Features:**
- Multi-class classification (PD, AD, Healthy Controls)
- Transfer learning with 5 pre-trained models
- Data augmentation techniques for improved robustness
- Grad-CAM visualization for model interpretability
- Achieved up to **96% accuracy** with EfficientNetB3

##  Dataset

**Source:** [Alzheimer Diseases 3 Class](https://www.kaggle.com/datasets/farjanakabirsamanta/alzheimer-diseases-3-class) from Kaggle

The dataset contains approximately 6,471 MRI brain images:
- 3,010 Healthy Controls
- 2,561 Alzheimer's Disease cases
- 900 Parkinson's Disease cases

##  Models

This project evaluates five pre-trained CNN architectures:

1. **EfficientNetB3** - Best overall accuracy (96%)
2. **MobileNetV3 Large** - Balanced performance
3. **ResNet50** - Consistent results across all classes
4. **TF-MobileNetV3 Small** - Fastest training time, ideal for real-time applications
5. **Twins-SVT-Large** - Vision transformer approach

##  Getting Started

### Installation
```bash
# Clone the repository
git clone https://github.com/ScenerYOne/Convolutional-Neural-Networks.git
cd Convolutional-Neural-Networks

# Install required packages
pip install -r requirements.txt
```

### Quick Start
```python
# Train a model
python train.py 

# Make predictions
python predict.py --model_path models/efficientnetb3_best.h5 --image_path path/to/mri.jpg

# Generate Grad-CAM visualization
python gradcam.py --model_path models/efficientnetb3_best.h5 --image_path path/to/mri.jpg
```

##  Key Highlights

- **Data Augmentation:** Rotation and zoom techniques improve model robustness
- **Transfer Learning:** Pre-trained models accelerate training and improve accuracy
- **Interpretability:** Grad-CAM visualizations show which brain regions influence predictions
- **Clinical Application:** Designed to assist healthcare professionals in diagnosis

##  Future Work

- Expand dataset with more diverse samples
- Implement early-stage disease detection
- Deploy as web application for clinical use
- Optimize models for edge devices

##  Documentation

For detailed methodology, complete results, and technical analysis, please refer to our research paper:
**[📄 Read the Full Research Paper](https://drive.google.com/file/d/1SWf-UpqfQQSJLgUu9h_Eb8t9Ix1CNb8c/view?usp=sharing)**

---

