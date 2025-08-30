***

# RecycleVision: Garbage Image Classification Using Deep Learning

Automate the classification of garbage images into categories like plastic, metal, glass, paper, and more using deep learning and computer vision.

***

## Table of Contents

- [Project Overview](#project-overview)
- [Business Use Cases](#business-use-cases)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Installation](#installation)
- [Usage](#usage)
  - [Data Preparation](#data-preparation)
  - [Model Training & Evaluation](#model-training--evaluation)
  - [Streamlit App](#streamlit-app)
- [Deliverables](#deliverables)
- [References](#references)

***

## Project Overview

The goal is to build and deploy a deep learning model that classifies images of waste into types such as plastic, metal, glass, cardboard, paper, organic, etc. This solution enables automated recycling bins, reduced manual sorting, education on segregation, and environmental data analytics[1].

***

## Business Use Cases

- *Smart Recycling Bins:* Automated waste bin sorting.
- *Municipal Waste:* Reduce manual sorting, save time and labor.
- *Educational Tools:* Teach proper waste segregation.
- *Analytics:* Analyze waste composition and trends[1].

***

## Dataset

You can choose any one of the following public datasets (available on Kaggle):

| Dataset Name                     | Classes (#)     | Example Classes                                                | Images   |
|----------------------------------|-----------------|---------------------------------------------------------------|----------|
| *Garbage Classification*       | 6               | cardboard, glass, metal, paper, plastic, trash                 | ~2,467   |
| *Garbage Classification (12 c)*| 12              | paper, cardboard, biological, metal, plastic, various glasses, batteries, clothes, shoes, trash | ~15,150  |
| *Garbage Classification V2*    | 10              | 10 classes, recycling focused                                  | Varies   |

*Directory Structure Example*:

dataset_root/
    cardboard/
        ...
    glass/
        ...
    ...

Organize images into subfolders named after classes[1].

***

## Project Workflow

1. *Data Preparation*
   - Download and extract dataset.
   - Organize into class-based folders.

2. *Data Cleaning & Preprocessing*
   - Resize images to 224x224.
   - Normalize pixel values.
   - Augment images (rotation, flipping, zoom).

3. *Exploratory Data Analysis (EDA)*
   - Visualize class distribution.
   - Display sample images per class.

4. *Model Development*
   - Use transfer learning (e.g., MobileNetV2, ResNet50, EfficientNetB0).
   - Freeze base layers, add dense layers for classification.

5. *Model Evaluation*
   - Metrics: Accuracy, Precision, Recall, F1-Score, Confusion Matrix.

6. *Best Model Selection*
   - Pick model with highest balanced F1-Score.

7. *Application Development*
   - Build Streamlit app for image upload and prediction interface.

8. *Deployment*
   - Deploy via Streamlit Cloud or run locally[1].

***

## Installation

1. *Clone the repository:*
    bash
    git clone <your-repo-url>
    cd <your-repo-folder>
    

2. *Install required packages:*
    bash
    pip install -r requirements.txt
    
    Example packages:
    - tensorflow
    - numpy
    - opencv-python
    - scikit-learn
    - streamlit

3. *Download and organize the dataset* (see above structure).

***

## Usage

### Data Preparation

- Place dataset in the required folder structure.
- Update the class_names variable in code to match selected dataset.

### Model Training & Evaluation

- Run preprocessing and training scripts (sample for MobileNetV2):
    bash
    python train.py
    
- Evaluate using provided metrics; confusion matrix and classification report will be displayed/output.

### Streamlit App

- Launch the app for image classification:
    bash
    streamlit run app.py
    
- Upload a garbage image, receive predicted class and confidence, and see top-3 predictions[1].

***

## Deliverables

- Cleaned, labeled dataset
- Preprocessing scripts (resize, normalize, augment)
- Trained deep learning model (MobileNetV2, ResNet50, EfficientNetB0, etc.)
- Evaluation report with metrics and confusion matrix
- Streamlit app for interactive classification
- Step-by-step project and deployment documentation[1]

***

## References

- [Kaggle: Garbage Classification Datasets][1]
- TensorFlow & Keras documentation
- Streamlit documentation

***

*Project Created By:* Vinodhini  
*Verified By:* Nehlath  
*Approved By:* Nehlath  
*Institution:* GUVIHCL Skill Up. Level Up

***

For project guidance, join the scheduled clarification or live evaluation sessions as referenced in your project PDF.

Citations:
[1] Garbage-Image-Classification-Using-Deep-Learning.pdf https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/83152373/9266ffce-6a4d-4062-9d1b-aa4b839b19fb/Garbage-Image-Classification-Using-Deep-Learning.pdf
