# Online Shoppers Purchasing Intention Prediction

## Problem Statement
This project predicts whether an online shopping session will end in a purchase. It can help e-commerce teams identify likely buyers and understand which browsing behaviour is linked to purchases.

## Dataset
- **Name:** Online Shoppers Purchasing Intention Dataset
- **Source:** UCI Machine Learning Repository
- **Link:** https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset
- **Rows / Columns:** 12,330 rows, 18 columns (original dataset)

## Tools Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

## Workflow
1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Multi-Model Training (Logistic Regression, Decision Tree, Random Forest)
6. Hyperparameter Tuning
7. Evaluation & Model Comparison
8. Deployment Recommendation

## Model Comparison Table
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression (baseline, all features) | 0.889 | 0.772 | 0.416 | 0.541 | 0.902 |
| Decision Tree (all features) | 0.867 | 0.570 | 0.605 | 0.587 | 0.760 |
| Random Forest (all features) | 0.905 | 0.744 | 0.594 | 0.661 | 0.924 |
| Random Forest (top 10 features, tuned) | 0.888 | 0.618 | 0.741 | 0.674 | 0.904 |

## Deployment Recommendation
The tuned Random Forest is recommended when the goal is to find as many potential buyers as possible. It has the highest recall (0.741) and F1 score (0.674) in the table. The trade-off is lower precision (0.618), accuracy and ROC-AUC than the full-feature Random Forest.

## Results
- **Best Model:** Tuned Random Forest (top 10 features)
- **Key Metrics:** F1 = 0.674, Recall = 0.741, ROC-AUC = 0.904
- **Top Factors / Drivers:**
  - PageValues: average value of the pages visited, with the strongest correlation with Revenue (0.49)
  - ExitRates: how often the visited pages were the last page of a visit; higher values are linked to fewer purchases

## Screenshots
![EDA Chart](Images/eda_chart.png)
![Model Comparison](Images/model_comparison.png)
![ROC Curve](Images/roc_curve.png)
![Confusion Matrix](Images/confusion_matrix.png)

## Future Improvements
- Compare performance with and without PageValues, as it may leak information about the purchase
- Try an additional ensemble model such as Gradient Boosting
- Deploy the best model as a simple web app

## Author
Tanisha
