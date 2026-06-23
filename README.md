# 🏃 Human Activity Recognition Using Machine Learning and Deep Learning

## 📌 Project Overview

Human Activity Recognition (HAR) is the task of automatically identifying human activities using data collected from smartphone sensors such as accelerometers and gyroscopes.

This project implements a complete end-to-end Human Activity Recognition pipeline using both **Machine Learning** and **Deep Learning** techniques. Multiple algorithms are trained, evaluated, and compared to classify six different human activities.

---

## 📂 Dataset

**Dataset:** UCI Human Activity Recognition Using Smartphones Dataset

The dataset contains sensor signals collected from 30 participants performing six daily activities while carrying a smartphone.

### Activities

- Walking
- Walking Upstairs
- Walking Downstairs
- Sitting
- Standing
- Laying

### Dataset Statistics

| Description | Value |
|------------|------:|
| Training Samples | 7352 |
| Testing Samples | 2947 |
| Total Features | 561 |
| Subjects | 30 |
| Activities | 6 |

---

# 📁 Project Structure

```
Human-Activity-Recognition/

│
├── train.csv
├── test.csv
├── HAR_Project.ipynb
├── HAR_LSTM_Model.keras
├── best_model.pkl
├── README.md
└── requirements.txt
```

---

# ⚙️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- XGBoost
- Google Colab

---

# 📊 Project Workflow

```
Dataset

      │

      ▼

Data Loading

      │

      ▼

Data Preprocessing

      │

      ▼

Exploratory Data Analysis

      │

      ▼

Feature Scaling

      │

      ▼

Label Encoding

      │

      ▼

Train Validation Split

      │

      ▼

Machine Learning Models

      │

      ▼

Deep Learning Models

      │

      ▼

Model Evaluation

      │

      ▼

Prediction on Test Dataset

      │

      ▼

Save Best Model
```

---

# 🔍 Data Preprocessing

The following preprocessing steps were performed:

- Loaded training and testing datasets
- Checked missing values
- Removed duplicate records
- Analyzed class distribution
- Removed the `subject` column
- Label encoded activity labels
- Standardized numerical features using StandardScaler
- Applied Principal Component Analysis (PCA) for visualization

---

# 📈 Exploratory Data Analysis

The following visualizations were created:

- Activity Distribution
- Subject Distribution
- Feature Histograms
- Feature Boxplots
- Correlation Heatmap
- PCA Scatter Plot
- Feature Importance
- Variance Analysis

---

# 🤖 Machine Learning Models

The following machine learning algorithms were implemented:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- XGBoost

Each model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

---

# 🧠 Deep Learning Models

The following deep learning models were implemented:

- Artificial Neural Network (ANN)
- Simple Recurrent Neural Network (RNN)
- Long Short-Term Memory (LSTM)

The LSTM model includes:

- Stacked LSTM layers
- Batch Normalization
- Dropout
- Early Stopping
- Learning Rate Scheduler
- Model Checkpointing

---

# 📊 Evaluation Metrics

The following metrics were used to evaluate model performance:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

---

# 📈 Model Performance

| Model | Accuracy |
|--------|---------:|
| Logistic Regression | 95% |
| KNN | 94% |
| Decision Tree | 93% |
| Random Forest | 98% |
| SVM | 98% |
| XGBoost | 99% |
| ANN | 95% |
| RNN | 94% |
| LSTM | 96% |

> **Note:** Results may vary slightly depending on the train-validation split and random seed.

---

# 📦 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Human-Activity-Recognition.git
```

Move into the project directory

```bash
cd Human-Activity-Recognition
```

Install the required libraries

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Project

Open the notebook

```
HAR_Project.ipynb
```

Upload

```
train.csv
test.csv
```

Run all notebook cells sequentially.

---

# 📚 Libraries Used

```python
numpy
pandas
matplotlib
seaborn
scikit-learn
tensorflow
keras
xgboost
```

---

# 📌 Features

- Complete end-to-end pipeline
- Data preprocessing
- Exploratory Data Analysis
- Feature scaling
- Machine Learning implementation
- Deep Learning implementation
- Model comparison
- Performance visualization
- Test prediction
- Model saving
- Clean and modular code

---

# 🚀 Future Improvements

- CNN-LSTM Hybrid Model
- Bidirectional LSTM
- GRU with Attention Mechanism
- Hyperparameter Optimization using Optuna
- Real-time Activity Recognition
- Model Deployment using Flask or FastAPI
- Streamlit Web Application
- Mobile Application Integration

---

# 🎯 Learning Outcomes

Through this project, the following concepts were implemented:

- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis
- Data Visualization
- Supervised Machine Learning
- Deep Learning
- Model Evaluation
- Hyperparameter Tuning
- Model Comparison
- Model Saving and Loading

---

# 👨‍💻 Author

**Subhrashis**

Aspiring Data Scientist | Machine Learning Engineer | Deep Learning Enthusiast

---

# ⭐ If you found this project useful

Please consider giving this repository a ⭐ on GitHub.
