# Healthcare Appointment No-Show Prediction

Predicts which patients are likely to miss appointments and suggests how to reduce no-shows.

![Dashboard](images/dashboard.png)

## Folders
- `notebook/` - Python cleaning, analysis and model
- `dashboard/` - Power BI dashboard
- `data/` - data used by the dashboard
- `report/` - project report (PDF)

## Tools
Python (Pandas, Matplotlib, Scikit-learn), Google Colab, Power BI

## Dataset
[Kaggle: Medical Appointment No Shows](https://www.kaggle.com/joniarroba/noshowappointments)

## Results
- 110,521 appointments after cleaning, no-show rate 20.19%
- Decision tree: accuracy 0.56, precision 0.30, recall 0.85, ROC AUC 0.72
- Waiting time was the strongest factor

## Recommendations
Offer earlier dates, send reminders for long waits, call high-risk patients, keep a standby list.
