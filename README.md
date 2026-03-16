# Vegetation-Condition-Monitoring on Wadjuk Noongar Country
2025 S2 Data Mining Classification Project


📌 Project Overview

This project builds a machine learning pipeline to classify vegetation condition on Wadjuk Noongar Country using simulated environmental sensor and satellite data.
Each land parcel is classified into:

- Healthy
- Degraded
- At Risk
  
The dataset reflects real-world challenges such as missing values, outliers, class imbalance, and noisy features.

The goal was to design a full end‑to‑end data mining workflow: data preparation → model training → tuning → evaluation → prediction.

🗂️ Dataset
- Train samples: 5000
- Test samples: 500
- Features: 32 environmental, geographic, and disturbance-related attributes
- Issues identified:
- Missing values
- Duplicate rows
- Outliers
- Mixed data types
- Class imbalance
- Different feature scales

🛠️ Data Preparation

A full preprocessing pipeline was designed to ensure data quality and model performance.

✔️ Key Steps
- Removed irrelevant attributes (e.g., index)
- Handled missing values
  - Dropped columns with >50% missing (e.g., Latitude)
  - Imputed numeric features using mean
- Removed duplicate rows (50 duplicates)
- Checked duplicate attributes via correlation analysis
- One-Hot Encoding for categorical features
- Scaling
  - MinMaxScaler → uniformly distributed features
  - StandardScaler → normally distributed features
  - RobustScaler → features with outliers
- Outlier handling using IQR (training set only)
- Dimensionality reduction using PCA (95% variance → 21 components)
- Addressed class imbalance using SMOTE oversampling

🤖 Models & Classification

Four classifiers were trained, tuned, and evaluated:
Model : 
  - Decision Tree : Tuned criterion, max_depth, min_samples_split
  - K-NN : Tuned k, distance metric, and weights
  - Naive Bayes : Tuned var_smoothing
  - Random Forest : Tuned n_estimators, criterion, max_depth, min_samples_split 


✔️ Validation Strategy

- Stratified 5-Fold Cross-Validation
  
  Ensures proportional class representation in each fold and reduces bias from class imbalance.

📊 Model Performance (Validation)

- Model :         CV Accuracy | Validation Accuracy | Notes
  
  Random Forest : ~93%        |  88%                | Best overall performance
  
  Decision Tree : ~82%        |  79%                | Strong, interpretable
  
  K-NN          : ~87%        |  76%                | Sensitive to noise/outliers
  
  Naive Bayes   : ~78%        |  77%                | Struggles with overlapping classes


✔️ Final Models Selected
  - Random Forest
  - Decision Tree
    These two models were used to generate final predictions for the test dataset.

📁 Output

The project produces: Answers_<SID>.csv


Format:

index, Predict1, Predict2

5000, Healthy, Healthy

5001, Healthy, Degraded

...

5499, AtRisk, Degraded



🧠 Key Learnings
  - Handling class imbalance (SMOTE) significantly improves minority-class recall
  - PCA reduces dimensionality while preserving variance
  - Stratified CV is essential for imbalanced datasets
  - Random Forest provides the best balance of accuracy and robustness
  - Decision Trees offer interpretability with competitive performance


🔍 Future Improvements
  - Explore Gradient Boosting or XGBoost
  - Incorporate domain knowledge from Indigenous land management
  - Analyze feature importance for ecological insights
  - Experiment with cost-sensitive learning for minority classes


📚 References
  - SMOTE oversampling
  - Missing data handling
  - Outlier detection
  - Feature scaling (scikit-learn)
  - Hyperparameter tuning (GridSearchCV)
  - Cross-validation strategies


📦 Repository Structure

📁 project/

     ├── README.md
     ├── report_Song_23310067.pdf
     ├── notebook_23310067.ipynb
     ├── Answers_23310067.csv
     └── data/
        ├── Assignment2025S2.sqlite
        └── ...



