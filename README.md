# 🏥 Stroke Prediction using Machine Learning

📌 Project Overview

This project focuses on predicting the likelihood of stroke in patients using the Healthcare Stroke Dataset.
Various machine learning models were applied to evaluate performance in detecting stroke cases. 
The project explores data preprocessing techniques, statistical tests, feature engineering, handling class imbalance, and model optimization.

📊 Dataset Information

The dataset consists of the following features:

gender → Male, Female, or Other

age → Age of the patient (binned into categories for analysis)

hypertension → 0 = No, 1 = Yes

heart_disease → 0 = No, 1 = Yes

ever_married → Yes or No

work_type → Type of occupation (Private, Govt, Self-employed, etc.)

Residence_type → Urban or Rural

avg_glucose_level → Average glucose level in blood

bmi → Body Mass Index (checked for normality using Shapiro-Wilk test)

smoking_status → Smoking habits (never, former, smokes, unknown)

stroke → Target variable (1 = Stroke, 0 = No Stroke)

⚙️ Methodology

🔹 Data Preprocessing

Checked missing values and handled accordingly

Applied Shapiro-Wilk Test on BMI to check for normal distribution

Binned Age into categories for better interpretation

Encoding categorical variables using One-Hot / Label Encoding

Applied Standard Scaler to normalize continuous variables

🔹 Model Training & Evaluation

Baseline models applied: Logistic Regression, Decision Tree, Random Forest, XGBoost, SVC

Performed Grid Search for hyperparameter tuning

Evaluated models with Accuracy, Precision, Recall, F1-score, and ROC-AUC

🔹 Class Imbalance Handling

Initial results were poor due to imbalanced dataset (very few stroke cases compared to non-stroke)

Applied resampling techniques (e.g., SMOTE / RandomOverSampler)

After balancing, models achieved significantly better ROC-AUC scores and improved recall for minority class

📈 Results
Without Class Imbalance Handling

Models showed high accuracy (>95%) but poor recall and F1 for stroke cases (Class 1)

This indicates models were biased towards predicting the majority class

With Class Imbalance Handling

ROC-AUC improved across all models

Recall and F1-score for stroke detection increased

Best performance achieved using Decision Tree and Random Forest after class balancing

📂 Files in Repository

stroke_baseline.ipynb → First attempt without class imbalance handling (poor results)

stroke_balanced.ipynb → Applied class imbalance handling, improved ROC-AUC and recall

🚀 Conclusion

Stroke prediction is a highly imbalanced classification problem

Handling class imbalance is critical for meaningful model performance

✒ Future work:

Explore deep learning models

Feature importance analysis for interpretability

🔗 References

Kaggle Stroke Dataset  [LINK](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset)

Academic papers on imbalanced classification in healthcare

🙋‍♀️ Author

SONIA FIRDOUS
