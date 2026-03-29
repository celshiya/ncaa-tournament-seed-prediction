# 🏀 NCAA Final Four Analytics Challenge
### Kaggle Competition | Two-Stage Tournament Prediction Model

Predict which NCAA basketball teams make the tournament and what seed they receive — using a two-stage machine learning pipeline built on historical NET rankings, win-loss records, and strength-of-schedule metrics.

🔗 **Competition:** [Final Four Analytics Challenge on Kaggle](https://www.kaggle.com/competitions/final-four-analytics-challenge-26)

---

## 📌 Project Overview

| Stage | Task | Model |
|-------|------|-------|
| **Stage 1** | Predict tournament selection (made it or not) | Random Forest Classifier |
| **Stage 2** | Predict seeding (1–16) for selected teams | Gradient Boosting Regressor |

---

## 🔬 Feature Engineering

Key features engineered from raw team data:

- **Win percentages** — overall, conference, non-conference, road
- **Quadrant records** — Q1/Q2/Q3/Q4 win-loss rates (NCAA's strength-of-schedule metric)
- **NET rankings** — current rank, previous rank, improvement trend
- **Strength of schedule** — `NETSOS`, `NETNonConfSOS`, `AvgOppNET`
- **Bid type** — auto-qualifier vs. at-large encoding
- **Conference encoding** — label-encoded conference affiliation

---

## 🛠️ Tech Stack

- **Python** (pandas, numpy)
- **scikit-learn** — Random Forest, Gradient Boosting, Label Encoding
- **Matplotlib / Seaborn** — visualization

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Data
Download the competition data from Kaggle and place in the project root:
- `NCAA_Seed_Training_Set2.0.csv`
- `NCAA_Seed_Test_Set2.0.csv`

### Run
Open and run `FF_Analytics_Challenge.ipynb` top to bottom.

---

## 🗂️ Repository Structure

```
├── FF_Analytics_Challenge.ipynb   # Full two-stage prediction pipeline
├── requirements.txt
└── README.md
```

---

## 📄 License

Submitted as part of the Kaggle Final Four Analytics Challenge 2026.
