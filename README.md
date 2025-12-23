# Heart Disease Prediction Model

A machine learning project that predicts the likelihood of heart disease using Decision Tree and XGBoost classifiers.

## 📋 Project Overview

This project builds and compares two machine learning models to predict heart disease based on patient health metrics. The models are trained on a comprehensive heart disease dataset and evaluated using standard classification metrics.

## 🎯 Features

- **Exploratory Data Analysis (EDA)**: Comprehensive data visualization and correlation analysis
- **Data Preprocessing**: Feature encoding and standardization
- **Model Training**: Two models implemented:
  - Decision Tree Classifier
  - XGBoost Classifier
- **Model Evaluation**: Accuracy, confusion matrix, and classification reports
- **Feature Importance**: Visual ranking of the most important features
- **Prediction System**: Test cases for single and batch predictions

## 📊 Dataset

The dataset includes the following features:
- Age, Sex, Cholesterol, Resting Blood Pressure
- Fasting Blood Sugar, Resting ECG, Max Heart Rate
- Exercise-Induced Angina, Oldpeak (ST Depression)
- ST Slope, Chest Pain Type, Heart Disease (Target)

## 🚀 Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd data_analytics
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## 📖 Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook heart_prediction.ipynb
```

2. Run all cells to:
   - Install required packages
   - Load and explore the data
   - Train both models
   - Evaluate and compare performance
   - Make predictions on test cases

## 📈 Model Performance

Both models are evaluated on:
- **Accuracy**: Percentage of correct predictions
- **Precision & Recall**: Per-class performance metrics
- **Confusion Matrix**: Distribution of true/false positives and negatives

## 🔧 Model Files

- `decision_tree_heart.pkl`: Serialized Decision Tree model
- `xgboost.pkl`: Serialized XGBoost model

These models can be loaded for making predictions without retraining:
```python
import pickle

with open("decision_tree_heart.pkl", "rb") as f:
    dt_model = pickle.load(f)
```

## 📁 Project Structure

```
data_analytics/
├── heart_prediction.ipynb      # Main Jupyter notebook
├── heart.csv                   # Dataset
├── decision_tree_heart.pkl     # Trained Decision Tree model
├── xgboost.pkl                 # Trained XGBoost model
├── README.md                   # Project documentation
├── requirements.txt            # Python dependencies
└── .gitignore                  # Git ignore rules
```

## 🛠️ Dependencies

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost
- shap

See `requirements.txt` for specific versions.

## 💡 Key Insights

- Feature importance analysis reveals which health metrics are most predictive
- Model comparison shows trade-offs between interpretability and performance
- Proper data scaling and encoding are crucial for model accuracy

## 📝 License

This project is open source and available for educational purposes.

## 👨‍💻 Author

Created as a machine learning analysis project.
