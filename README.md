# People Analytics Attrition Predictor

> CEO-Track Portfolio Project | ML-Powered Workforce Intelligence

---

## Business Problem

The average cost to replace an employee is 1.5-2x their annual salary. For a 500-person company with 15 percent annualized attrition, that is $4-8M in replacement costs per year.

85 percent of attrition is preventable if you know who is at risk 60-90 days before they resign.

This system identifies at-risk employees 60-90 days before they resign and recommends targeted retention interventions by team, role, and individual.

## Decision This Enables

Which 20 employees are most likely to resign in the next 90 days, and what specific actions should their managers take today?
This system answers that question with SHAP-explainable predictions and manager action playbooks.

## Measurable Impact

- Voluntary attrition: 15 percent reduced to under 10 percent (-33 percent)
- Annual retention savings: $2-4M for 500-person company
- HR intervention accuracy: 40 percent to 85 percent
- Manager action rate on recommendations: tracked and optimized

## Features

- XGBoost attrition prediction model with SHAP explainability
- 30/60/90-day risk horizon modeling
- Manager action playbooks based on risk drivers
- Org-level attrition risk heatmap by department and team
- Flight risk early warning system with automated alerts
- Retention intervention tracking and ROI measurement
- Streamlit dashboard for HR and executive use
- Privacy-preserving: predictions shown only to authorized managers

## Tech Stack

| Component | Technology |
|-----------|-----------|
| ML Model | XGBoost + SHAP |
| Framework | scikit-learn |
| Dashboard | Streamlit |
| Database | PostgreSQL |
| HR Data | Workday API, BambooHR |
| Alerts | Slack + Email |
| Deployment | Docker + AWS |

## Project Structure

```
people-analytics-attrition-predictor/
├── app/
│   ├── main.py                     # Streamlit dashboard
│   ├── pages/
│   │   ├── 01_risk_overview.py     # Org-level risk heatmap
│   │   ├── 02_individual_risk.py   # Individual predictions
│   │   └── 03_interventions.py     # Retention tracking
├── models/
│   ├── attrition_model.py          # XGBoost + SHAP model
│   ├── feature_engineering.py      # HR feature creation
│   └── intervention_recommender.py # Action playbook engine
├── data/
│   └── generate_synthetic_data.py  # IBM HR dataset compatible
├── tests/
├── Dockerfile
└── requirements.txt
```

## Quick Start

```bash
git clone https://github.com/shobharanip/people-analytics-attrition-predictor
cd people-analytics-attrition-predictor
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python data/generate_synthetic_data.py
python models/attrition_model.py  # Train model
streamlit run app/main.py
```

## Key ML Features Used

- Years at company, tenure in role
- Monthly salary vs market rate
- Performance rating trend (3 reviews)
- Manager quality score
- 360 feedback sentiment score
- Promotion recency and frequency
- Training hours and internal mobility
- Work-life balance score
- Team attrition contagion risk
- Workload indicators (hours logged, PTO unused)

## Sample Risk Output

```
ATTRITION RISK SUMMARY - June 14, 2026

HIGH RISK (90+ day probability > 60%): 8 employees
At-risk total compensation: $1.2M/yr

Top Risk - Senior Engineer, Eng Team B
Risk Score: 87/100 | Horizon: 45 days
Top Drivers:
  1. No promotion in 28 months (tenure peer avg: 18 months)
  2. Manager turnover: 3rd manager in 14 months
  3. Salary 22% below market (Levels.fyi benchmark)
Recommended Actions:
  - Promotion conversation within 7 days
  - Salary adjustment to market ($24K increase)
  - 1:1 with VP Eng this week
```

## License
MIT License

## Author
Shobha Rani P | AI Strategy and Executive Analytics
GitHub: https://github.com/shobharanip

Part of the CEO-Track AI Portfolio# people-analytics-attrition-predictor
Workforce analytics project to predict employee attrition and recommend data-driven retention actions
