# Motor Imagery EEG Pre-processing and Classification

> **Collaboration Note**: This project was developed as a partnered research effort with **ajrajn**.

## Project Overview
This repository focuses on the decoding of Motor Imagery (MI) and Motor Execution (ME) tasks using high-density EEG data. The project implements a comprehensive pipeline—from advanced signal pre-processing and feature extraction to machine learning classification—to distinguish between real and imagined physical movements.

## Task Design
The classification is based on four distinct experimental conditions:
* **Task 1**: Physical execution (open/close) of the left or right fist.
* **Task 2**: Mental imagery of opening/closing the left or right fist.
* **Task 3**: Physical execution of opening/closing both fists or both feet.
* **Task 4**: Mental imagery of opening/closing both fists or both feet.

## Methodology
The pipeline leverages neuroscientific principles of Event-Related Desynchronization (ERD) and Event-Related Synchronization (ERS):

1.  **Pre-processing**: Signal cleaning and channel selection based on a literature review of relevant motor cortex regions.
2.  **Feature Extraction**:
    * **Power Spectral Density (PSD)**: Identifying predominant frequencies associated with specific motor tasks.
    * **Wavelet Transform**: Capturing the time-frequency dynamics of ERD/ERS during transition states.
3.  **Classification**: 
    * Implementation of a robust **SVM (Support Vector Machine)** pipeline.
    * Utilization of a **StandardScaler** for feature normalization and a **GridSearchCV** for hyperparameter optimization (testing linear vs. RBF kernels and varying C parameters).
    * Evaluation using **Stratified K-Fold cross-validation** to ensure model stability.

## Implementation Details
* **Language**: Python
* **Key Libraries**: `mne`, `scikit-learn`, `numpy`, `scipy`.
* **Environment**: Designed for Google Colab/Jupyter Notebooks.

## How to Use
1. Load the EEG dataset containing relevant annotations (T0, T1, T2).
2. Run the pre-processing cells to isolate motor cortex activity.
3. Execute the classification pipeline to perform hyperparameter tuning and view final accuracy reports.
