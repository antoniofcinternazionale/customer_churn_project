📊 Customer Churn Prediction – Logistic Regression
A complete end‑to‑end analysis of customer churn, including data exploration, feature engineering, model training, evaluation, and business‑focused insights.
This project demonstrates practical analytics skills and the ability to translate model outputs into actionable retention strategies.

🚀 Project Overview
The goal of this project is to predict customer churn and identify the key factors that drive customers to leave.
Using Logistic Regression, the project focuses on:
- Understanding churn patterns
- Handling class imbalance
- Building an interpretable model
- Extracting actionable business insights
- Recommending targeted retention strategies
This project is designed to reflect real‑world analytics work: clear reasoning, clean workflow, and business impact.

📁 Repository Structure
├── customer_churn_analysis.ipynb        # Main Jupyter Notebook
├── data/                                # Dataset 
├── README.md                            # Project documentation
└── images/                              # Visuals



🔍 Key Steps in the Analysis
1. Exploratory Data Analysis (EDA)
- Distribution of key variables
- Churn rates across customer segments
- Correlation heatmap
- Tenure and customer service call patterns

2. Data Preprocessing
- Train/test split
- Standardization of numerical features
- Handling class imbalance with class_weight='balanced'

3. Model Training
- Logistic Regression with scaled features
- Hyperparameter adjustments (max_iter=1000)
- Focus on recall to better detect churners

4. Model Evaluation
- Confusion matrix
- Precision, recall, F1‑score
- Comparison of baseline vs improved model
- Interpretation of trade‑offs (recall vs precision)

5. Feature Importance
- Ranking coefficients by absolute value
- Identifying top churn drivers
- Connecting model outputs to business context

📈 Key Findings
Top Churn Drivers
- International Plan – strongest predictor of churn
- Geographic Location – certain states show higher churn risk
- Customer Service Calls – more calls = higher churn probability
- Medium Tenure (150–250 days) – elevated churn risk in this group

📊 Model Performance
- Recall improved from 25% → 72% after scaling and class balancing
- Model is more sensitive to churners, reducing missed churn cases
- Precision decreases, but this trade‑off is acceptable for retention use‑cases

🧠 Business Insights & Retention Strategies
Based on the model’s findings, the business can take targeted actions:
- Review International Plan pricing and experience
- Improve service quality in high‑churn states
- Prioritize outreach to customers with frequent support calls
- Engage medium‑tenure customers (150–250 days) before they leave
These actions directly address the strongest churn drivers identified by the model.

🛠️ Tools & Technologies
- Python
- Pandas, NumPy
- Scikit‑learn
- Matplotlib, Seaborn
- Jupyter Notebook

🙌 About the Author
Antonio – Aspiring Data Analyst focused on turning data into clear, actionable insights.
Actively seeking junior data analyst roles.
