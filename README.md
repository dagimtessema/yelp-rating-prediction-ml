#  🎯 Yelp Rating Prediction with Multiple Linear Regression
A machine learning project that predicts Yelp business ratings using multiple linear regression analysis. The model combines business attributes, user metrics, and review sentiment to forecast restaurant ratings with R² = 0.68 on test data.

## 📊 Overview

This project demonstrates a complete data science workflow using the Yelp Open Dataset:

   Predicts: Business rating (1-5 stars) 
   Features: 24 business, user, and review metrics
   Model: Linear Regression with feature engineering
   Performance: R² = 0.68 on test data
   Dataset: Yelp Open Dataset (business, review, user, check-in data,etc)
  
## 🛠️ Methodology

    Data Loading: Processed JSON files with pandas
    Feature Engineering: Created sentiment scores, user activity metrics, and business attributes
    Model Training: Linear regression with 24 engineered features
    Evaluation: R² scores, scatter plots, and residual analysis

## 📈 Key Results

    Training R²: 0.68
    Testing R²: 0.67
    Best Predictor: Average review sentiment
    Model Performance: Minimal overfitting (0.01 difference)

## 🧠 Technologies Used

    Python Libraries: pandas, scikit-learn, matplotlib, seaborn, numpy
    Development Environment: Jupyter Notebook
    Data Format: JSON (Yelp Open Dataset)
    Version Control: Git with Git LFS for large files

## 🚀 Getting Started
Prerequisites

Make sure you have Python and Jupyter Notebook installed:
``` bash
 python --version
jupyter --version
```

## Installation
  1. Clone the repository:
 ``` bash
 git clone https://github.com/yourusername/yelp-rating-prediction-ml.git
 cd yelp-rating-prediction-ml
```
 2. Install required packages:
``` bash
pip install -r requirements.txt
```
 3. Launch Jupyter Notebook:
``` bash
jupyter notebook yelp_regression_Dagim.ipynb
```

## 📁 File Structure
├── yelp_regression_Dagim.ipynb    # Main analysis notebook
├── README.md                      # Project documentation
├── requirements.txt               # Python dependencies
├── .gitignore                     # Files to ignore
├── .gitattributes                 # Git LFS configuration
└── data/
    └── raw/                       # Original JSON files
        ├── yelp_business.json
        ├── yelp_review.json
        ├── yelp_user.json
        └── yelp_checkin.json

## 📊 Key Findings
    Sentiment Analysis: Review sentiment is the strongest predictor of business ratings
    Business Attributes: Features like WiFi and parking have minimal impact on ratings
    User Metrics: Average number of friends and review count contribute to predictions
    Model Limitations: Human behavior and subjective experiences create inherent prediction limits

## 🎯 How It Works
The model takes multiple business and user features as input and predicts the expected Yelp rating:

    Input: Business attributes (categories, price range, amenities), user metrics (average friends, review count), review sentiment
    Output: Predicted 1-5 star rating
    Use Case: Restaurant rating prediction and business performance analysis

## 🚧 Future Improvements
    Implement ensemble methods (Random Forest, XGBoost)
    Add text analysis from review content
    Include geographic and time-based features
    Explore non-linear relationships between features

## 📈 Model Performance
The regression model shows strong correlation between predicted and actual ratings, with most predictions clustering around the diagonal line in the test set evaluation. Heteroscedastic behavior still observed due to the prediction limitation caused by human behavior and subjective factors.
