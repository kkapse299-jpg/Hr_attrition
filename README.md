# HR Attrition Analysis & Prediction

## Project Overview
This project focuses on analyzing employee attrition and predicting employee turnover using Python, Snowflake SQL, and Machine Learning.

The project uses HR employee data to identify attrition patterns, understand key factors affecting employee turnover, and provide insights through an interactive Streamlit dashboard.

## Project Objectives
- Analyze employee attrition patterns.
- Identify factors affecting employee turnover.
- Perform Exploratory Data Analysis (EDA).
- Build a Machine Learning model to predict employee attrition.
- Create an interactive HR analytics dashboard.

## Technologies Used
- Python
- Snowflake SQL
- Pandas
- NumPy
- Scikit-learn
- Random Forest Classifier
- SMOTE
- Matplotlib
- Seaborn
- Plotly
- Streamlit

## Project Workflow

1. Connected to Snowflake to retrieve HR employee data.
2. Performed data analysis and preprocessing using Python.
3. Conducted Exploratory Data Analysis (EDA).
4. Analyzed attrition by department, overtime, and monthly income.
5. Applied SMOTE to handle imbalanced data.
6. Trained a Random Forest Classification model.
7. Evaluated the model using classification metrics.
8. Developed an interactive dashboard using Streamlit.

## Dashboard Features
- Total employee count.
- Employees who left the organization.
- Overall attrition rate.
- Average monthly income.
- Attrition analysis by department.
- Attrition analysis by overtime.
- Age distribution analysis.
- Job satisfaction analysis.
- Feature importance visualization.
- Employee attrition prediction.

## Project Structure

```text
hr_attrition/
│
├── app.py
├── main.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── models/
│   └── attrition_model.pkl
│
├── outputs/
│   ├── attrition_by_department.png
│   ├── attrition_by_overtime.png
│   └── salary_vs_attrition.png
│
└── src/
    ├── connect_snowflake.py
    ├── eda.py
    └── train_model.py
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd hr_attrition
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Snowflake Credentials

Create a `.env` file in the project folder and add your Snowflake credentials:

```text
SNOWFLAKE_USER=your_username
SNOWFLAKE_PASSWORD=your_password
SNOWFLAKE_ACCOUNT=your_account
SNOWFLAKE_WAREHOUSE=your_warehouse
SNOWFLAKE_DATABASE=your_database
SNOWFLAKE_SCHEMA=your_schema
```

Use your own Snowflake account details. Never upload the `.env` file to GitHub.

### 6. Run the Project Pipeline

```bash
python main.py
```

This runs the Snowflake connection, EDA, and model training scripts.

### 7. Run the Streamlit Dashboard

```bash
streamlit run app.py
```

## Machine Learning Model

**Algorithm:** Random Forest Classifier

**Data Balancing:** SMOTE

**Model Evaluation:**
- Accuracy Score
- Classification Report
- Confusion Matrix

## Author

**Kartik Kapse**

Aspiring Data Analyst | Python | SQL | Power BI | Data Analytics
