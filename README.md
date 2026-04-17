1️⃣ Library Import & Data Loading
Imported required libraries (Pandas, NumPy, Scikit-learn, etc.)
Loaded dataset and performed initial inspection
2️⃣ Descriptive Statistics
Used .describe() 
Analyzed distribution and structure of variables
3️⃣ Data Cleaning
Dropped unnecessary columns
Kept only relevant features
4️⃣ Target Variable Creation
Original variable: credit_score (good, standard, poor)
Created new binary variable: score

Mapping:

poor → 1 (default)
good / standard → 0 (non-default)
Checked distribution using .value_counts()
5️⃣ Missing Value Treatment
Checked missing values using .isnull().sum()
Imputed using:
Mean
Median
Mode
Min / Max
6️⃣ WOE Transformation
Applied WOE transformation to:
Numerical variables (after binning)
Categorical variables

Advantages:

Captures relationship with target
Handles non-linearity
Improves interpretability
7️⃣ Distribution Analysis
Checked whether variables follow:
Normal distribution
Non-normal distribution
8️⃣ Correlation Analysis & Feature Selection
Selected variables based on:

✔ Target relationship:

Kept variables with ≥ 10% correlation with target

✔ Intercorrelation:

Kept variables with ≤ 70% correlation among themselves
9️⃣ Input-Output Definition
Defined:
X (independent variables)
y (target variable = score)
🔟 Train-Test Split
Split dataset:
70% training
30% testing
1️⃣1️⃣ Evaluation Function Development
Built custom function to calculate:
Confusion Matrix
AUC Score
Gini Coefficient
1️⃣2️⃣ Model Building
Built Logistic Regression model
Trained using WOE-transformed features
1️⃣3️⃣ Model Evaluation
Evaluated model using:
Confusion Matrix
AUC Score
Gini Score
Visualized performance:
ROC Curve
1️⃣4️⃣ Variable-Level Analysis
Calculated Gini score for each variable
Compared:
Train dataset performance
Test dataset performance
🚀 Deployment
🔹 Deployment 1: WOE-Based Data
Used dataset: prod_data_with_woe.xlsx
Applied model directly (already transformed data)
Generated predictions using:
model.predict_proba()

✔ Output:

Probability of Default (PD) for each customer
🔹 Deployment 2: Real Values Data
Used dataset: test_data_real_values.xlsx
Applied full preprocessing pipeline:
WOE transformation
Feature preparation
Generated predictions:

✔ Output:

Probability of Default (PD) for each customer
