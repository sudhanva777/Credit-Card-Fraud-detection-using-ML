# Credit Card Fraud Detection

A comprehensive machine learning project for detecting fraudulent credit card transactions using various classification algorithms and data balancing techniques.

## 📋 Problem Statement

For many banks, retaining high profitable customers is the number one business goal. Banking fraud, however, poses a significant threat to this goal for different banks. In terms of substantial financial losses, trust and credibility, this is a concerning issue to both banks and customers alike.

In the banking industry, credit card fraud detection using machine learning is not only a trend but a necessity for them to put proactive monitoring and fraud prevention mechanisms in place. Machine learning is helping these institutions to reduce time-consuming manual reviews, costly chargebacks and fees as well as denials of legitimate transactions.

This project detects fraudulent credit card transactions with the help of Machine learning models.

## 📊 Dataset

The dataset includes credit card transactions made by European cardholders over a period of two days in September 2013. 

- **Total Transactions**: 284,807
- **Fraudulent Transactions**: 492 (0.172% of total)
- **Class Distribution**: Highly imbalanced dataset
- **Features**: 
  - `Time`: Seconds elapsed between the first transaction and subsequent transactions
  - `Amount`: Transaction amount
  - `V1-V28`: Principal components obtained using PCA (to maintain confidentiality)
  - `Class`: Target variable (1 for fraud, 0 for normal)

## 🛠️ Technologies Used

- **Python 3.x**
- **Libraries**:
  - NumPy
  - Pandas
  - Matplotlib
  - Seaborn
  - Scikit-learn
  - XGBoost
  - imbalanced-learn (for SMOTE, ADASYN, RandomOverSampler)

## 📁 Project Structure

```
DV/
│
├── Credit_Card_Fraud_Detection.ipynb  # Main Jupyter notebook
├── README.md                           # Project documentation
├── requirements.txt                    # Python dependencies
└── .gitignore                          # Git ignore file
```

## 🚀 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd DV
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Download the dataset:
   - The dataset used is the Credit Card Fraud Detection dataset
   - Place the `creditcard.csv` file in the appropriate directory
   - Update the file path in the notebook accordingly

## 📝 Methodology

### 1. Exploratory Data Analysis (EDA)
- Data understanding and visualization
- Class distribution analysis
- Correlation analysis
- Feature engineering (Time feature transformation)

### 2. Data Preprocessing
- Train-test split (80-20)
- Feature scaling (where applicable)

### 3. Model Building

The project implements and compares multiple machine learning models:

#### Models Tested:
- **Logistic Regression** (with L1 and L2 regularization)
- **K-Nearest Neighbors (KNN)**
- **Decision Tree** (with Gini and Entropy criteria)
- **Random Forest**
- **XGBoost**
- **Support Vector Machine (SVM)** (with Sigmoid kernel)

#### Cross-Validation Techniques:
- **RepeatedKFold Cross Validation**
- **StratifiedKFold Cross Validation**

#### Class Imbalance Handling:
- **Random Oversampling**
- **SMOTE (Synthetic Minority Oversampling Technique)**
- **ADASYN (Adaptive Synthetic Sampling)**

### 4. Hyperparameter Tuning
- RandomizedSearchCV for XGBoost optimization
- Fine-tuning of best performing models

## 📈 Results

### Best Model Performance

**Logistic Regression with L2 Regularisation (StratifiedKFold CV - without oversampling)**
- This model provided the best overall results

**XGBoost with Random Oversampling (StratifiedKFold CV)**
- Best performance among oversampling techniques
- ROC-AUC Score: 0.9815
- Accuracy: 99.93%
- Optimal Threshold: 0.0172

### Key Findings

1. The dataset is highly imbalanced (0.172% fraud cases)
2. Logistic Regression with L2 regularization performed best on imbalanced data
3. XGBoost with Random Oversampling showed excellent results after balancing
4. Feature importance analysis revealed V14, V17, and V10 as top contributing features

## 📊 Visualizations

The notebook includes various visualizations:
- Class distribution plots
- Correlation heatmaps
- Feature distribution comparisons (normal vs fraud)
- Confusion matrices
- ROC curves
- Feature importance plots

## 🔧 Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook Credit_Card_Fraud_Detection.ipynb
```

2. Update the dataset path in the notebook (currently configured for Google Colab)

3. Run all cells sequentially

## 📋 Requirements

See `requirements.txt` for the complete list of dependencies.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 👤 Author

Credit Card Fraud Detection Project

## 🙏 Acknowledgments

- Dataset: Credit Card Fraud Detection dataset from Kaggle
- Research collaboration: Worldline and the Machine Learning Group

## 📞 Contact

For questions or suggestions, please open an issue in the repository.

