# Telecom Customer Intelligence

### UC05 – Telecom Customer Plan Fit & Retention
**Team:** HUB-B8  
**Business Scenario:** NovaLink Mobile

An end-to-end data analytics and machine learning project focused on understanding telecom customer behaviour, predicting customer churn, and improving retention strategies.

The project uses a simulated dataset of **600,000 customer records** and covers data preprocessing, SQL, exploratory data analysis, statistical analysis, machine learning, deep learning, and business insights.

---

## Project Objective

Identify customers who are likely to leave the telecom company within the next 30 days and prioritize the highest-risk customers for review.

The retention team can review only **8% of eligible customers**, making effective prioritization important.

## Project Workflow

### 1. Data Cleaning & Preprocessing
- Collected JSONL data using HTTP GET.
- Removed 7,200 duplicate records.
- Handled missing and invalid values.
- Standardized categorical features.
- Performed data validation and quality checks.

### 2. Exploratory Data Analysis & SQL
- Analyzed customer churn across different plans.
- Calculated churn rates and business KPIs.
- Visualized customer usage and service patterns.
- Performed SQL queries using SQLite.

### 3. Statistical Analysis
- Calculated a 95% confidence interval.
- Performed two-proportion Z-tests.
- Compared churn rates across contract and plan categories.

### 4. Machine Learning & Deep Learning
- Logistic Regression
- Gradient Boosting
- Multi-Layer Perceptron (MLP)
- K-Means Clustering
- Regression for next-month data usage prediction

### 5. Model Evaluation
- Used time-based training, validation, and testing.
- Evaluated models using ROC-AUC, PR-AUC, precision, and recall.
- Selected the best model using validation results.
- Analyzed prediction errors and simulated business costs.

---

## Key Results

| Metric | Result |
|---|---|
| Total Records | 600,000 |
| Records After Cleaning | 592,800 |
| Selected Model | Gradient Boosting |
| Test ROC-AUC | 0.7427 |
| Test PR-AUC | 0.4112 |
| Precision at 8% | 51.84% |
| Recall at 8% | 24.22% |
| Customers Selected for Review | 8,411 |
| Simulated Cost Reduction | 22.63% |

*The cost reduction is based on a simulated scenario, not actual financial savings.*

---

## Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Database | SQLite, SQL |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow, Keras |
| Statistics | SciPy |
| Environment | Jupyter Notebook |

---

## Repository Structure

```text
Telecom-Customer-Plan-Fit-and-Retention/
│
├── HUB-B8_UC05_Telecom_Plan_Fit_Analysis.ipynb
├── HUB-B8_UC05_Output_Results.csv
├── HUB-B8_UC05_Summary.pdf
├── HUB-B8_UC05_Model_Card.pdf
├── requirements.txt
└── README.md
```

---

## How to Run

**1. Clone the repository**

```bash
git clone https://github.com/buradakavi-varshini/Telecom-Customer-Plan-Fit-and-Retention.git
```

**2. Open the project directory**

```bash
cd Telecom-Customer-Plan-Fit-and-Retention
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the `.ipynb` file and run the cells in order.

**Note:** The original dataset must be available through the configured data source to reproduce the analysis.

---

## Project Deliverables

- Jupyter Notebook with complete analysis
- Data cleaning and preprocessing
- SQL queries and visualizations
- Statistical hypothesis testing
- Machine learning and deep learning models
- Customer segmentation
- Regression analysis
- Model evaluation and business insights
- Output Results CSV
- Model Card and Sponsor Summary

---

## Business Recommendation

Use the Gradient Boosting model to prioritize the top **8% of customers** with the highest predicted churn risk.

The retention team should review customer history, contract details, and service quality before deciding on appropriate actions.

A controlled experiment is recommended to measure whether retention interventions actually reduce churn.

---

## Conclusion

This project demonstrates how data analytics and predictive modelling can support customer retention decisions. By combining statistical analysis, machine learning, and deep learning, it provides a practical approach to identifying high-risk customers and making better use of limited review capacity.


