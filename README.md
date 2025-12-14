# Employee Performance Evaluation Using Machine Learning

## Project Overview
This project implements a machine learning-based system to evaluate and predict employee performance. The system analyzes various employee attributes and work-related metrics to classify performance levels, helping organizations make data-driven decisions regarding workforce management.

## Dataset
- **File**: `Employe_Performance_dataset.csv`
- Contains employee performance data with multiple features including demographics, work metrics, and performance ratings

## Project Structure
```
project/
├── Employe_Performance_dataset.csv    # Dataset file
├── empp.ipynb                          # Main Jupyter notebook with analysis
├── Project Proposal_ Employee Performance Evaluation Using Machine Learning.pdf
└── README.md                           # This file
```

## Implementation

### Technologies Used
- **Python 3.x**
- **Libraries**:
  - `pandas` - Data manipulation and analysis
  - `numpy` - Numerical computing
  - `scikit-learn` - Machine learning models and preprocessing
  - `xgboost` - Gradient boosting classifier
  - `matplotlib` & `seaborn` - Data visualization

### Machine Learning Models
The project evaluates multiple classification algorithms:
1. **Random Forest Classifier**
2. **Gradient Boosting Classifier**
3. **XGBoost Classifier**
4. **Logistic Regression**
5. **Support Vector Machines (SVM)**

### Workflow
1. **Data Exploration**
   - Load and inspect dataset
   - Statistical analysis
   - Missing value detection

2. **Data Preprocessing**
   - Handle missing values
   - Encode categorical variables
   - Feature scaling/normalization

3. **Model Training**
   - Split data into training and testing sets
   - Train multiple ML models
   - Hyperparameter tuning

4. **Model Evaluation**
   - Accuracy metrics
   - Confusion matrices
   - Classification reports
   - Model comparison

5. **Visualization**
   - Feature importance analysis
   - Performance metrics visualization
   - Data distribution plots

## Getting Started

### Prerequisites
```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn
```

### Running the Project
1. Clone or download the project files
2. Ensure the dataset `Employe_Performance_dataset.csv` is in the project directory
3. Open `empp.ipynb` in Jupyter Notebook or VS Code
4. Run the cells sequentially to execute the analysis

## Key Features
- Comprehensive exploratory data analysis (EDA)
- Multiple machine learning model comparison
- Performance evaluation metrics
- Visual insights through plots and charts
- Scalable preprocessing pipeline

## Results
The notebook contains detailed results including:
- Model accuracy comparisons
- Classification reports for each model
- Confusion matrices
- Feature importance rankings

## Future Enhancements
- Deep learning models (Neural Networks)
- Real-time performance prediction API
- Interactive dashboard for HR departments
- Integration with HR management systems

## Author
Project developed as part of AI coursework (CS-4/AI2)

## Date
December 2025
