# Crowdfunding Campaign Success Prediction
### Task 1 - Data Exploration & Preprocessing
- Loaded and inspected dataset
- Handled missing values and duplicates
- Encoded categorical variables
- Feature selection using correlation & importance
- Train-Test Split (80% Train / 20% Test)
- Feature scaling with StandardScaler for KNN, SVM

### Task 2 - Model Building
Built 5 classification models:
1. Random Forest Classifier
2. Decision Tree Classifier
3. K-Nearest Neighbors (KNN)
4. Naive Bayes Classifier
5. Support Vector Machine (SVM)

### Task 3 - Model Evaluation
Evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report
- Train vs Test comparison

### Task 4 - Cross-Validation & Hyperparameter Tuning
- 5-Fold Cross-Validation for stability check
- GridSearchCV / RandomizedSearchCV for tuning
- Best parameters identified for each model

### Task 5 - Model Comparison & Selection
- Compared all models on same test data
- Selected best model based on Accuracy + F1-Score + CV Score
  
 ## 🏆 Best Model

### Random Forest Classifier

**Why it won:**
- Highest Accuracy and F1-Score
- Most stable Cross-Validation score
- Handles non-linear data and mixed features well
- Reduces overfitting using ensemble learning
- Gives Feature Importance for business insights

**Top Influencing Factors:**
1. Pledged Amount
2. Number of Backers
3. Funding Goal
4. Campaign Duration
5. Category

## 💡 Key Insights

- Campaigns with more backers and higher pledged amount are more likely to succeed.
- Lower funding goals have a higher success rate.
- Shorter campaigns (around 30 days) perform better than very long campaigns.
- Technology and Creative categories show higher engagement.

## ⚖️ Strengths & Weaknesses

**Random Forest**
- Strength: High accuracy, robust, handles outliers
- Weakness: Less interpretable, slower to train

**Decision Tree**
- Strength: Easy to interpret, fast
- Weakness: Prone to overfitting

**KNN**
- Strength: Simple, no assumptions
- Weakness: Slow on large data, sensitive to scaling

**Naive Bayes**
- Strength: Very fast, good for large data
- Weakness: Assumes features are independent

**SVM**
- Strength: Good for complex boundaries
- Weakness: Slow on large datasets, needs tuning

---

## 🔮 Possible Improvements

- Try XGBoost / LightGBM for better performance
- Use SMOTE if classes are imbalanced
- Add new features like `pledged / goal ratio` and `backers per day`
- Use SHAP for model explainability

## 🚀 How to Run

### 1. Clone the Repository

git clone https://github.com/YOUR_USERNAME/Crowdfunding-Campaign-Success-Prediction.git

## 🛠️ Tech Stack

**Language:** Python
**Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn, XGBoost
**ML Models:** Logistic Regression, Random Forest, XGBoost, LightGBM
**Tools:** Jupyter Notebook, VS Code, Git

Crowdfunding-Campaign-Success-Prediction/
│
├── data/
│ ├── ks-projects-201801.csv
│ └── cleaned_data.csv
│
├── notebooks/
│ ├── 01_EDA.ipynb
│ ├── 02_Preprocessing.ipynb
│ └── 03_Model_Training.ipynb
│
├── src/
│ ├── preprocess.py
│ ├── train.py
│ └── predict.py
│
├── models/
│ └── best_model.pkl
│
├── screenshots/
│ └── dashboard.png
│
├── app.py
├── requirements.txt
└── README.md

## 🏁 Conclusion

This project successfully built and compared five machine learning classification models — Random Forest, KNN, Decision Tree, Naive Bayes, and SVM — to predict whether a crowdfunding campaign will be Successful or Unsuccessful.

Through data preprocessing, feature selection, scaling, cross-validation, and hyperparameter tuning using GridSearchCV, all models were fairly evaluated using Accuracy, Precision, Recall, F1-Score, and Confusion Matrix.

**Random Forest Classifier emerged as the best-performing model**

Achieving the highest accuracy, F1-score, and most stable cross-validation score. It handled non-linear relationships, categorical features, and feature importance effectively compared to other models.

The project proves that campaign factors such as **funding goal, pledged amount, backer engagement, campaign duration, and category** play a crucial role in determining success. A lower, realistic goal, shorter duration (around 30 days), and higher backer engagement significantly increase the chances of success.

This model can help creators, businesses, and investors make data-driven decisions before launching a campaign — by setting realistic goals, choosing the right duration, and improving campaign strategy to maximize the probability of success.
