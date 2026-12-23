# 🍽️ Restaurant Cost Prediction Using Machine Learning

## 📌 Project Overview

The restaurant industry is highly competitive, and pricing plays a significant role in customer decision-making and business performance.

This project focuses on predicting the approximate cost of dining at a restaurant using machine learning techniques. It analyzes restaurant-related attributes such as restaurant type, cuisines, location, customer ratings, customer votes, and operating hours to estimate the expected dining cost.

The project uses Natural Language Processing (NLP), feature engineering, and LightGBM regression to build a predictive model.

## 🎯 Project Objectives

- Analyze restaurant data to identify factors influencing dining costs.
- Perform exploratory data analysis and data preprocessing.
- Extract meaningful information from textual restaurant attributes.
- Apply NLP techniques to transform categorical text into numerical features.
- Engineer additional features to improve model performance.
- Build a regression model to predict restaurant costs.
- Evaluate model performance using Root Mean Squared Error (RMSE).

## 📂 Dataset Description

The project uses two datasets:

| Dataset | Records | Description |
|---|---:|---|
| Training Data | 12,690 | Restaurant details with actual cost |
| Testing Data | 4,231 | Restaurant details for cost prediction |

### Features

| Feature | Description |
|---|---|
| TITLE | Restaurant category or establishment type |
| RESTAURANT_ID | Unique restaurant identifier |
| CUISINES | Cuisines offered by the restaurant |
| TIME | Restaurant operating hours |
| CITY | Restaurant location (city) |
| LOCALITY | Specific restaurant locality |
| RATING | Customer rating |
| VOTES | Number of customer votes |
| COST | Target variable representing approximate restaurant cost |

## 🛠️ Technologies & Libraries

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Natural Language Processing:** TF-IDF Vectorizer
- **Regression Algorithm:** LightGBM
- **Model Validation:** K-Fold Cross-Validation

## ⚙️ Project Workflow

### 1. Data Loading
- Imported training and testing datasets using Pandas.
- Examined dataset dimensions and feature distributions.

### 2. Exploratory Data Analysis (EDA)
- Analyzed restaurant categories and locations.
- Examined missing values across different attributes.
- Investigated customer ratings and voting patterns.
- Explored restaurant characteristics and their relationship with pricing.

### 3. Data Preprocessing
- Handled missing values in ratings, cities, localities, and votes.
- Converted customer ratings into numerical values.
- Extracted numerical vote counts from textual data.
- Applied label encoding to categorical location features.

### 4. Feature Engineering

Created additional features to improve predictive performance:

- Combined city and locality information.
- Generated statistical aggregation features using city and locality.
- Calculated mean, median, minimum, maximum, and standard deviation for ratings and votes.
- Created restaurant and location-based frequency features.
- Generated interaction features using ratings and votes.

### 5. Natural Language Processing (NLP)

Applied TF-IDF (Term Frequency-Inverse Document Frequency) vectorization to extract meaningful numerical representations from:

- Restaurant titles
- Cuisine descriptions
- Operating hours

This enabled the machine learning model to process textual information effectively.

### 6. Model Development

Implemented **LightGBM Regressor**, a gradient boosting framework designed for efficient and high-performance machine learning.

The model was configured with:
- Regression objective
- RMSE evaluation metric
- 30 leaves
- Learning rate of 0.1
- Feature fraction of 0.5
- Bagging fraction of 0.7
- Early stopping to control training

### 7. Model Evaluation

The dataset was divided into training and validation subsets using a 75:25 split.

The model was evaluated using Root Mean Squared Error (RMSE).

**Validation Result:**

| Metric | Result |
|---|---:|
| Validation RMSE (log-transformed target) | 0.356678 |
| Best Iteration | 161 |

*Note: RMSE is calculated on the log1p-transformed restaurant cost, not directly in the original currency scale.*

### 8. Prediction and Submission

- Generated predictions for the test dataset.
- Applied inverse log transformation using `expm1()` to convert predictions back to the original cost scale.
- Rounded predicted costs to the nearest integer.
- Exported predictions into an Excel submission file.

Output file: `MH_v3_lgb.xlsx`

## 📁 Project Structure

```text
Restaurant-Cost-Prediction-ML/
│
├── input/
│   ├── Data_Train.xlsx
│   └── Data_Test.xlsx
│
├── notebooks/
│   └── Restaurant_Cost_Prediction.ipynb
│
├── outputs/
│   └── MH_v3_lgb.xlsx
│
├── README.md
└── requirements.txt
```

## 🚀 Installation & Execution

### Step 1: Clone the repository

```bash
git clone https://github.com/IronmanRDJ/Restaurant-Cost-Prediction-ML.git
```

### Step 2: Navigate to the project

```bash
cd Restaurant-Cost-Prediction-ML
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Jupyter Notebook

```bash
jupyter notebook
```

Open the `Restaurant_Cost_Prediction.ipynb` notebook and execute the cells sequentially.

## 🔮 Future Enhancements

- Experiment with CatBoost, XGBoost, and ensemble regression models.
- Perform advanced hyperparameter optimization.
- Improve feature engineering and text processing.
- Implement robust cross-validation and leakage-safe aggregation techniques.
- Develop an interactive restaurant cost prediction application using Streamlit.
- Deploy the trained model as a REST API.

## 👨‍💻 Author

**Vishal Birajdar**

Data Science | Machine Learning | Predictive Analytics

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback.

**Project Domain:** Machine Learning | Regression | NLP | Predictive Analytics
