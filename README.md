📊 Bank Marketing Analysis & Customer Subscription Prediction

📌 Project Overview

This project focuses on analyzing customer data from a bank marketing campaign and building machine learning models to predict whether a customer will subscribe to a term deposit.

The goal is to combine data analysis + business insights + predictive modeling to improve marketing effectiveness.

---

🎯 Objectives

- Perform Exploratory Data Analysis (EDA)
- Identify key factors influencing customer subscription
- Build multiple classification models
- Compare model performance using evaluation metrics
- Provide business recommendations

---

📂 Dataset

- Source: UCI Bank Marketing Dataset (via Kaggle)
- Contains customer demographic, financial, and campaign-related features

Target Variable:

- "deposit" → (Yes / No)

---

🔍 Exploratory Data Analysis (EDA)

Key analyses performed:

- Customer demographics (age, job, marital status, education)
- Financial attributes (balance)
- Campaign details (contact type, month, campaign count)
- Previous campaign outcomes (pdays, previous, poutcome)

📊 Key Insights

- Students, retired, and unemployed customers show higher subscription rates
- Cellular contact method leads to better conversion
- Previous successful campaigns strongly increase chances of subscription
- Higher campaign frequency reduces success rate
- Call duration has strong impact but was excluded due to data leakage

---

🧹 Data Preprocessing

- Converted target variable into binary format
- Removed "duration" column to avoid data leakage
- Encoded categorical variables
- Split dataset into training and testing sets
- Applied scaling for Logistic Regression

---

🤖 Machine Learning Models Used

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

---

📊 Model Performance

Model| Accuracy| ROC-AUC
Logistic Regression| 82%| 0.90
Decision Tree| 78%| 0.78
Random Forest| 83%| 0.91
Gradient Boosting| 83%| 0.91

---

⚖️ EDA vs Model Insights

- EDA revealed strong trends in job type and previous outcomes
- Models highlighted campaign-related features as most important
- Some visually strong features had lower predictive importance

👉 This demonstrates the difference between visual analysis and statistical learning

---

💡 Business Recommendations

- Focus on customers with successful past interactions
- Use cellular communication channels
- Avoid excessive campaign contacts
- Target high-conversion segments (students, retired customers)

---

✅ Conclusion

- Models achieved ~83% accuracy and ~0.91 ROC-AUC
- Ensemble models performed slightly better than others
- Logistic Regression also delivered strong performance
- Dataset shows moderate complexity with both linear and non-linear patterns

---

🚀 Future Improvements

- Hyperparameter tuning (GridSearchCV)
- Try advanced models like XGBoost / LightGBM
- Perform cross-validation
- Deploy model using Flask / Streamlit

---

🛠️ Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

---

📎 Project Structure

├── bank_marketing_analysis.ipynb
├── README.md

---

🌟 Key Takeaway

This project demonstrates the ability to:

- Perform structured EDA
- Build and compare ML models
- Translate data insights into business decisions

---

🔗 Connect

If you found this project useful or interesting, feel free to connect and discuss!
