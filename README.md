# Credit-Card-Default-Risk-Prediction
Machine Learning project for predicting credit card payment defaults using Python, exploratory data analysis, classification models, and model evaluation.
Machine Learning project for predicting credit card payment defaults using Python, exploratory data analysis, classification models, and model evaluation.
Credit Card Default Risk Prediction
Banking Analytics | Credit Risk Modelling | Machine Learning
1. Project Overview
This project explores credit card customer behaviour and develops machine learning models to predict payment defaults.

The objective is to understand the factors associated with credit risk and demonstrate how data analytics can support financial risk management.

The project combines exploratory data analysis, customer segmentation, statistical analysis and predictive modelling.

2. Business Problem
Credit card defaults can create financial losses for lending institutions.

Understanding customers' repayment behaviour and identifying potential risk factors can support:

Credit risk assessment
Portfolio monitoring
Customer risk segmentation
Early warning analysis
Risk-based business decisions
3. Dataset Description
The dataset contains information about customer accounts, payment behaviour, purchasing activity and delinquency.

The notebook initially examines approximately 100,000 records with 36 variables.

Important Variables
Variable	Description
default	Target variable indicating default status
age	Customer age
acct_status	Account status
acct_days_in_dc_12_24m	Days in debt collection
avg_payment_span_0_12m	Average payment period
acct_amt_added_12_24m	Account purchase amount
merchant_category	Merchant classification
recovery_debt	Recovered debt amount
4. Technologies Used
Python
Jupyter Notebook
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Logistic Regression
Random Forest
K-Means Clustering
GridSearchCV
5. Project Methodology
Step 1: Exploratory Data Analysis
Dataset structure examination
Descriptive statistics
Customer behaviour analysis
Default distribution analysis
Univariate and bivariate analysis
Correlation analysis
Step 2: Data Preprocessing
Missing value analysis
Missing value treatment
Duplicate identification
Categorical variable encoding
Feature scaling
Outlier analysis
Step 3: Customer Segmentation
K-Means clustering was explored to identify groups of customers with different account and repayment behaviours.

Three clusters were examined.

Step 4: Predictive Modelling
The notebook explores:

Logistic Regression
Random Forest Classification
Hyperparameter tuning using GridSearchCV
Step 5: Model Evaluation
Performance was examined using:

Accuracy
Precision
Recall
F1-Score
Confusion Matrix
ROC Curve
ROC-AUC
6. Preliminary Model Results
Logistic Regression
Metric	Test Result
Accuracy	98.7%
ROC-AUC	0.642
Default-class Precision	0.077
Default-class Recall	0.003
Default-class F1	0.005
These results highlight the challenge of predicting rare default events.

Although overall accuracy is high, the model identifies very few actual default cases.

Random Forest
The notebook also explores Random Forest modelling, including training and test evaluation.

Initial experiments show a gap between training and testing performance, indicating the need for further validation and overfitting analysis.

7. Business Insights
The analysis explores relationships involving:

Account delinquency
Payment delays
Debt collection history
Customer spending behaviour
Account status
Repayment patterns
Possible banking applications include:

Customer credit risk analysis
Portfolio risk monitoring
Early warning indicator development
Repayment behaviour segmentation
Credit portfolio analytics
These are potential applications, not validated production outcomes.

8. Important Limitations
The project is an educational machine learning study.

Some modelling and preprocessing steps require further verification, including:

Target leakage prevention
Missing target value treatment
Imbalanced classification handling
Consistent training and testing datasets
Model calibration
Independent validation
The models are not intended for real-world credit approval decisions.

9. Future Improvements
Improve default-class recall
Apply stratified cross-validation
Explore class weighting and resampling
Compare precision-recall curves
Add SHAP model explainability
Develop customer risk segmentation
Build a Power BI risk dashboard
Validate probability of default estimates
10. Project File
credit%20card%20default%20prediction.ipynb

11. Career Relevance
This project demonstrates practical experience in:

Banking and financial analytics
Exploratory data analysis
Credit risk modelling concepts
Machine learning classification
Customer segmentation
Model evaluation
Business-oriented data interpretation
12. Author
Naveen Kumar

GitHub: https://github.com/PCHNAVEEN

Focus Areas: Banking Analytics | Financial Data Science | Credit Risk | Machine Learning

Project Status: Exploratory analysis and initial machine learning experiments completed. Further validation and model improvement are planned.
