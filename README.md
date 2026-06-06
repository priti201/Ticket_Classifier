# Ticket Classifier — Automated Priority Classification System

Built an automated ticket priority classification system using **Linear SVC** and **TF-IDF vectorization** to categorize support tickets and assign them to appropriate teams. Created interactive dashboards to monitor ticket trends, priority distribution, and model performance — improving support efficiency and response times.

---

## Problem

Support teams were manually reading and routing hundreds of tickets daily. Wrong routing caused delays, wasted engineering time, and frustrated end users. There was no consistent way to prioritize urgent tickets over low-priority ones.

---

## Solution

A machine learning pipeline that automatically classifies incoming tickets by priority and routes them to the right team — reducing manual effort, improving response times, and surfacing operational insights through dashboards.

---

## Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| ML Model | Scikit-learn (Linear SVC) |
| Text Features | TF-IDF Vectorization |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Notebook | Jupyter |

---

## Results

- Automated ticket classification and priority assignment
- Reduced manual routing effort significantly
- Interactive dashboards monitoring ticket volume, priority distribution, and model confidence
- Improved support team efficiency and response times

---

## Visualizations

![Ticket Volume](chart1_ticket_volume.png)

![Priority Breakdown](chart2_priority_breakdown.png)

![Model Confidence](chart3_confidence.png)

![Operations Dashboard](chart4_operations_dashboard.png)

---

## Project Structure

```
├── Text_Ticket Classifier Demo.ipynb   # Main notebook
├── SPAM text message 20170820 - Data.csv  # Dataset
├── ticket_predictions.csv              # Model predictions output
├── chart1_ticket_volume.png            # Ticket volume over time
├── chart2_priority_breakdown.png       # Priority distribution
├── chart3_confidence.png               # Model confidence scores
├── chart4_operations_dashboard.png     # Operations dashboard
├── requirements.txt                    # Dependencies
└── README.md
```

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/priti201/Ticket_Classifier.git
cd Ticket_Classifier

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook "Text_Ticket Classifier Demo.ipynb"
```

---

## About

This project mirrors the production ML pipeline I built at Accenture, where a similar text classification system was deployed to automate IT ticket triage — achieving 85% classification accuracy and improving triage efficiency by 40%.

---

*Built by [Priti Nath](https://linkedin.com/in/pritinath) — Data Engineer | priti201.github.io*
