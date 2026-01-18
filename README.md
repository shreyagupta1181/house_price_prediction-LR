🏠 House Price Prediction using Linear Regression

📌 Project Overview
This project focuses on predicting house prices using Linear Regression by applying a complete end-to-end machine learning workflow. The goal was to build a strong baseline regression model while carefully handling real-world data challenges such as categorical variables, scale differences, and model assumptions.

🧠 Methodology
*Performed data cleaning and preprocessing, including:
*Handling invalid target values (price = 0)
*Encoding high-cardinality categorical features (city) using One-Hot Encoding
*Removing non-numeric and irrelevant columns
*Applied Standardization (StandardScaler) to ensure all features contribute equally to the model.
*Trained a Linear Regression model on the processed data.
*Evaluated performance using R² score and residual analysis.

📊 Model Performance
*R² Score: ~0.67
*The model explains approximately 67% of the variance in house prices.
*Residual analysis revealed:
*Heteroscedasticity (increasing error variance for higher-priced houses)
*Sensitivity to outliers, especially luxury properties
*These findings highlight the limitations of linear models on complex, real-world real estate data.

🔍 Key Insights
*Linear Regression serves as a strong baseline for price prediction.
*Housing prices exhibit non-linear behavior, particularly at higher price ranges.
*Residual diagnostics were crucial in understanding model limitations beyond numerical metrics.

🚀 Future Improvements
*Apply log-transformation on the target variable to reduce heteroscedasticity.
*Experiment with regularized models (Ridge, Lasso).
*Compare performance with tree-based models such as Random Forest or Gradient Boosting.

🛠️ Tools & Technologies
*Python
*Pandas, NumPy
*Scikit-learn
*Seaborn, Matplotlib
