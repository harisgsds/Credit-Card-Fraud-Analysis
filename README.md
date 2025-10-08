💳 Credit Card Fraud Detection using Machine Learning
🧠 Project Overview

  This project focuses on detecting fraudulent credit card transactions using various Machine Learning models.
  Fraud detection is a crucial task since financial frauds can cause significant losses.
  The goal of this project is to build and compare multiple models to accurately identify fraud while minimizing false positives.

🚀 Models Used

The following supervised learning models were implemented and evaluated:

  XGBoost Classifier
  Random Forest Classifier
  Logistic Regression
Each model was trained and tested using preprocessed transaction data, with special attention to class imbalance (fraud vs. non-fraud cases).

📊 Project Workflow

  Data Preprocessing
  Handled missing and duplicate values
  Normalized and Under Sampling
  Exploratory Data Analysis (EDA)
  Analyzed fraud distribution
  Model Building & Evaluation

Trained models: XGBoost, RandomForest, Logistic Regression

Evaluated using metrics such as:

  Accuracy
  Confusion Matrix

🧾 Results
Model	Accuracy	Key Insight:
  XGBoost Classifier	94%	Best overall performance with balanced precision-recall
  Random Forest Classifier	93%	Stable and interpretable results
  Logistic Regression	93%	Good baseline with consistent performance

🧩 Technologies Used

  Python
  pandas, NumPy
  matplotlib, seaborn
  scikit-learn
  XGBoost

📈 Key Insights

  Fraudulent transactions represent a very small fraction of total data — requiring careful resampling.
  Ensemble methods like XGBoost and RandomForest handle imbalance better than linear models.

🏁 Conclusion

  This project demonstrates how machine learning models can effectively identify fraudulent credit card transaction.
  Among the models tested, XGBoost achieved the highest accuracy of 94%, proving to be the most reliable for fraud detection.
