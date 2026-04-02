📊 Ensemble Methods Benchmarking
Random Forest vs XGBoost on California Housing Dataset
🚀 Project Overview

This project presents a comparative analysis of two powerful ensemble learning algorithms: Random Forest Regressor and XGBoost Regressor on the California Housing dataset.

The objective is to evaluate model performance based on:

Predictive accuracy
Training and inference time
Error distribution and model reliability

Ensemble methods are widely used for structured data problems because they combine multiple models to improve prediction performance and robustness.

🧠 Problem Statement

Predict median house prices using various socio-economic and geographical features such as:

Median Income
House Age
Average Rooms
Population
Latitude & Longitude

The task is framed as a supervised regression problem.

📂 Dataset
Dataset: California Housing Dataset (from Scikit-learn)
Features include:
MedInc (Median Income)
HouseAge
AveRooms
AveBedrms
Population
AveOccup
Latitude, Longitude

This dataset is commonly used for benchmarking regression models due to its real-world relevance and structured nature.

⚙️ Technologies Used
Python
NumPy, Pandas
Scikit-learn
XGBoost
Matplotlib / Seaborn
🔄 Workflow
Data Collection → Data Preprocessing → Train-Test Split → Model Training → Evaluation → Visualization
Steps:
Load dataset using Scikit-learn
Perform train-test split (80-20)
Train models:
Random Forest Regressor
XGBoost Regressor
Evaluate models using metrics
Visualize predictions vs actual values
📈 Models Used
🌲 Random Forest Regressor
Bagging-based ensemble method
Builds multiple decision trees
Reduces overfitting through averaging
⚡ XGBoost Regressor
Boosting-based algorithm
Sequentially improves weak learners
Known for high performance and efficiency
📊 Evaluation Metrics
Mean Squared Error (MSE)
R² Score
Training Time
Prediction Time
📉 Results Summary
Model	R² Score	MSE	Training Time	Prediction Time
Random Forest	~0.80	~0.25	Higher	Moderate
XGBoost	~0.83	~0.22	Very Fast	Very Fast
🔍 Key Insights
XGBoost achieved better accuracy and lower error
XGBoost trained significantly faster (~90x in experiments)
Random Forest performed well as a robust baseline model
Most prediction errors fall within acceptable deviation ranges
📊 Visualization
Actual vs Predicted plots
Reference line for perfect prediction
±1 Standard Deviation error bands

These visualizations help in understanding:

Model accuracy
Error spread
Prediction consistency
🧪 Key Learnings
Difference between Bagging (Random Forest) and Boosting (XGBoost)
Importance of evaluating models beyond accuracy metrics
Trade-offs between speed and performance
Role of visualization in interpreting model behavior
🚀 Future Improvements
Hyperparameter tuning (GridSearchCV / RandomizedSearchCV)
Feature engineering
Cross-validation
Trying advanced models:
LightGBM
CatBoost
Model explainability using SHAP
📌 Conclusion

Both models perform well on structured regression tasks, but:

👉 XGBoost outperforms Random Forest in:

Accuracy
Speed
Efficiency

👉 Random Forest remains valuable as:

A strong baseline
Easier to interpret and implement
👨‍💻 Author

Ayush

Data Analytics & AI Enthusiast
Skilled in Python, ML, and Data Visualization
