# 💳 Credit Card Fraud Detection Using Machine Learning

An end-to-end Machine Learning project that detects fraudulent credit card transactions using multiple classification algorithms and a proposed hybrid Autoencoder + XGBoost model.

The project focuses on handling highly imbalanced transaction data, comparing machine learning models, and evaluating fraud detection performance using multiple evaluation metrics.

## 🚀 Project Overview

Credit card fraud is a major challenge in digital financial transactions. Detecting fraudulent activities is difficult because legitimate transactions significantly outnumber fraudulent ones.

This project analyzes transaction data and builds machine learning models to classify transactions as:

- **0 – Genuine Transaction**
- **1 – Fraudulent Transaction**

The project also explores a hybrid approach that combines Autoencoder-based anomaly detection with XGBoost classification.

## ✨ Key Features

- Credit card transaction data analysis
- Exploratory Data Analysis (EDA)
- Missing value and duplicate detection
- Feature scaling using StandardScaler
- Handling class imbalance using SMOTE
- Multiple Machine Learning model implementations
- Autoencoder-based anomaly detection
- Proposed Hybrid Autoencoder + XGBoost model
- Model comparison and performance evaluation
- ROC and Precision-Recall curves
- Feature importance analysis
- Threshold optimization
- Inference latency and memory analysis

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| XGBoost | Gradient boosting |
| LightGBM | Gradient boosting |
| TensorFlow / Keras | Autoencoder implementation |
| Imbalanced-learn | SMOTE |
| Google Colab | Development environment |

## 📊 Dataset Information

The project uses a credit card transaction dataset containing 284,807 transactions.

| Dataset Details | Value |
|---|---:|
| Total Transactions | 284,807 |
| Genuine Transactions | 284,315 |
| Fraudulent Transactions | 492 |
| Total Features | 30 |
| Target Variable | Class |
| Fraud Percentage | 0.1727% |

The dataset contains anonymized PCA-transformed features (V1–V28), along with Time, Amount and Class.

**Note:** The dataset is highly imbalanced, making fraud detection challenging. Accuracy alone is not sufficient to evaluate model performance.

## ⚙️ Project Workflow

### 1. Data Collection and Exploration

- Load the credit card transaction dataset.
- Explore dataset structure and statistical summaries.
- Check missing values and duplicate records.
- Analyze genuine and fraudulent transaction distributions.

### 2. Exploratory Data Analysis (EDA)

Performed visual analysis using:

- Class distribution charts
- Fraud percentage analysis
- Transaction amount distribution
- Fraud vs. genuine transaction box plots
- Transaction time distribution
- Correlation heatmap

### 3. Data Preprocessing

- Removed duplicate records (1,081 duplicate rows identified).
- Applied StandardScaler to Time and Amount.
- Separated features and target variables.
- Split the dataset into 80% training and 20% testing using stratified sampling.
- Applied SMOTE only to the training dataset to handle class imbalance.

### 4. Machine Learning Models

The following models were implemented and evaluated:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. XGBoost
5. Support Vector Machine (SVM)
6. LightGBM

### 5. Proposed Hybrid Model

The project introduces a hybrid approach combining:

**Autoencoder + XGBoost**

Working methodology:

1. Train an Autoencoder using genuine transactions.
2. Calculate reconstruction errors to identify unusual transaction patterns.
3. Generate anomaly scores.
4. Combine anomaly scores with transaction features.
5. Train an XGBoost classifier on the combined feature set.
6. Evaluate the hybrid model against other machine learning approaches.

## 📈 Model Performance Comparison

The following results were obtained from the notebook:

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 97.37% | 5.31% | 87.37% | 10.02% | 92.38% |
| Decision Tree | 98.42% | 7.88% | 78.95% | 14.33% | 88.70% |
| Random Forest | 99.86% | 54.68% | 80.00% | 64.96% | 89.94% |
| XGBoost | 99.74% | 37.86% | 82.11% | 51.83% | 90.94% |
| LightGBM | 99.75% | 38.61% | 82.11% | 52.53% | 90.94% |
| Proposed Hybrid | 99.78% | 41.80% | 83.16% | 55.63% | 91.48% |

### Key Observations

- Random Forest achieved the highest accuracy, precision and F1-score among the compared models.
- Logistic Regression achieved the highest recall.
- The proposed Hybrid Model achieved 83.16% recall.
- The hybrid approach combines anomaly detection with supervised classification.
- Different classification thresholds affect the precision-recall trade-off.

**Threshold Analysis:** At a threshold of 0.7, the hybrid model achieved 62.10% precision, 81.05% recall and 70.32% F1-score in the notebook's threshold analysis.

## 📉 Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Precision-Recall AUC
- Confusion Matrix
- ROC Curve
- Precision-Recall Curve

Additional performance analysis included:

- Inference latency
- Transactions per second
- Memory consumption
- Bootstrap confidence interval analysis
- McNemar's statistical test

## 📂 Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── Fraud_Detection_Research.ipynb
│
├── README.md
│
└── Dataset/
    └── creditcard.csv
```

*The dataset is not included in the repository by default.*

## 💻 Installation and Execution

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Credit-Card-Fraud-Detection
```

### 3. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn xgboost lightgbm tensorflow statsmodels psutil
```

### 4. Run the Notebook

Open the notebook using Jupyter Notebook or Google Colab.

```bash
jupyter notebook
```

Upload the `creditcard.csv` dataset when prompted by the notebook.

Run the notebook cells sequentially to perform preprocessing, model training, evaluation and comparison.

## 🔮 Future Enhancements

- Develop a real-time credit card fraud detection application.
- Build an interactive dashboard using Streamlit.
- Integrate real-time transaction monitoring.
- Improve fraud detection precision.
- Implement explainable AI techniques (SHAP).
- Deploy the trained model using Flask or FastAPI.
- Integrate database storage for transaction monitoring.

## 🎯 Learning Outcomes

Through this project, I explored:

- Practical implementation of Machine Learning algorithms.
- Handling highly imbalanced datasets.
- Feature engineering and data preprocessing.
- Supervised and unsupervised learning techniques.
- Autoencoder-based anomaly detection.
- Hybrid Machine Learning architectures.
- Model evaluation and statistical performance analysis.

## 👨‍💻 Author

**Dnyandev Zagade**

B.Tech Computer Science and Engineering – Cybersecurity

**Areas of Interest:** Cybersecurity, Machine Learning, Artificial Intelligence and Data Science.

## 📜 License

This project is intended for educational and research purposes.

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback.
