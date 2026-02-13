🏠 Ames Housing Price Prediction:
-This project is an end-to-end machine learning implementation for predicting house sale prices using the Ames Housing dataset.
-It focuses on building a clean, reusable ML pipeline and training a regression model that can be used for real-world inference.

📌 Project Highlights:
-Real-world style ML workflow (experiment → model selection → deployment)
-Separate data preprocessing pipeline using Scikit-learn
-Stratified train-test split based on price categories
-Final model trained using Random Forest Regressor
-Supports both training and inference using saved .pkl files

📂 Project Structure:
-AmesHousing.csv
-AmesHousing_main.ipynb      # End-to-end ML workflow
-experiment.ipynb           # Model experimentation & comparison
-ames_model.pkl              # Trained model
-ames_pipeline.pkl           # Preprocessing pipeline
-README.md

⚙️ Workflow Overview:
-Load and clean the dataset
-Perform stratified train-test split
-Build preprocessing pipelines for numerical and categorical features
-Train and evaluate multiple models
-Save the best model and pipeline for inference

🧠 Model Details:
-Algorithm: Random Forest Regressor
-Target Variable: SalePrice
-Evaluation Metrics: R² Score, RMSE, MAE

🚀 How to Run:
-Clone the repository
-Install required libraries
-Run AmesHousing_main.ipynb to train or perform inference

📈 Learning Outcome:
-This project helped me understand how to structure a machine learning project end-to-end, from experimentation to deployment-ready code using pipelines and model persistence.


