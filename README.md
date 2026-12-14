# Telecom Customer Plan Fit and Retention

**Team:** HUB-B8  
**Use Case:** UC05  
**Project:** Telecom Customer Plan Fit and Retention  
**Business scenario:** NovaLink Mobile  
**Tools:** Python, Pandas, NumPy, SQLite, Scikit-learn, TensorFlow/Keras, Matplotlib, Seaborn

## Project Overview

This project studies customer plan usage and retention using a simulated telecom dataset covering January–December 2025. The main business question is: **Which customers should the retention team review first when it can contact at most 8% of eligible customers?**

We clean customer records, explore churn patterns, compare predictive models, group customers by usage behaviour, and estimate next-month data usage. Predictions are intended to support staff decisions, not automatically trigger retention offers.

## Project Workflow

1. Retrieve a JSONL batch using HTTP GET from a local server.
2. Inspect the dataset, remove exact duplicates, standardize categories, and handle invalid or missing values.
3. Use SQLite queries, KPIs, charts, and statistical tests to explore churn patterns.
4. Split data by time: **train (Jan–Aug 2025), validation (Sep–Oct 2025), test (Nov–Dec 2025)**.
5. Compare **Logistic Regression, Gradient Boosting, and a Keras MLP** for churn prediction.
6. Evaluate the highest-risk **8% review queue** and compare simulated business costs.
7. Create **four K-Means customer segments** and predict next-month usage with regression.
8. Review prediction errors, limitations, and potential next experiments.

## Key Results

The following figures are reported in the project's Sponsor Summary:

| Measure | Result |
|---|---:|
| Raw records | 600,000 |
| Exact duplicates removed | 7,200 |
| Observed churn rate (known outcomes) | 16.92% |
| Selected churn model | Gradient Boosting |
| Final test ROC-AUC | 0.7427 |
| Final test PR-AUC | 0.4112 |
| Precision in top 8% test queue | 51.84% |
| Recall in top 8% test queue | 24.22% |
| Test accounts in review queue | 8,411 |
| Next-month usage prediction test MAE | 4.30 GB |
| Next-month usage prediction test RMSE | 8.06 GB |

**Interpretation:** The 8% review queue identifies some churners, but misses most customers who churn. Its simulated cost advantage is **not measured financial savings** and does not prove that outreach prevents churn.

## Repository Files

```text
Telecom-Customer-Plan-Fit-and-Retention/
├── README.md
├── HUB-B8_UC05_Telecom_Plan_Fit_Analysis.ipynb
├── HUB-B8_UC05_Model_Card.pdf
├── HUB-B8_UC05_Summary.pdf
└── HUB-B8_UC05_Output_Results.csv
```

- **Notebook:** Data preparation, analysis, modelling, evaluation, and visualizations.
- **Model Card:** Intended use, model selection, performance, limitations, and human oversight.
- **Sponsor Summary:** Business question, findings, risks, and recommended next steps.
- **Output Results CSV:** A summary of project results; **not** the full customer dataset.

> File names in this section reflect the planned GitHub upload. Adjust them if your uploaded names differ.

## How to Run

1. Open the notebook in Jupyter Notebook or JupyterLab.
2. Install the Python packages used in the notebook:

   ```bash
   pip install pandas numpy requests matplotlib seaborn scipy statsmodels scikit-learn tensorflow
   ```

3. Obtain the **UC05 simulated JSONL dataset** from the course materials. It is not included in this repository.
4. The notebook's first cell expects a local HTTP server at `http://127.0.0.1:8000/` serving `UC05_Telecom_Plan_Fit_Unclean_600k.jsonl`. Start a server from the dataset folder with:

   ```bash
   python -m http.server 8000
   ```

5. Run notebook cells in order. A full run requires the dataset, a working local server, and enough memory for model training.

## Limitations and Responsible Use

- The dataset is **simulated**; findings should not be generalized to a real telecom provider.
- A high churn score is a prediction, not proof that a customer will leave.
- The top 8% queue cannot capture every churner; false positives also occur.
- Contract-related differences are **associations, not causal effects**.
- Business costs use classroom assumptions rather than real currency or demonstrated savings.
- A human should review account history and context before contacting customers.
- A controlled experiment is needed to test whether a retention action actually reduces churn.

## Team

**HUB-B8** — Add team member names and contributions here before final submission.

## Documentation

See the **Model Card** and **Sponsor Summary** PDFs for detailed evaluation and business interpretation.
