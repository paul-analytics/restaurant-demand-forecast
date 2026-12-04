# \# Restaurant Demand Forecast



This project uses Kaggle data on 829 Japanese restaurants to forecast the number of daily visitors.



\## The problem

Restaurant managers don't know how many customers will come each day. If they schedule too many staff on a quiet day they waste money, and if they schedule too few on a busy day, service suffers. This project forecasts daily visitors so managers can plan staffing ahead of time.



\## Data

\- Source: Kaggle, "Recruit Restaurant Visitor Forecasting"

\- Daily visits, reservations, store info (genre, area) and holidays, from January 2016 to April 2017

\- Limits: no weather or prices, and the data stops in April 2017



\## Questions this project answers

1. On average, how many more guests do restaurants get on weekends than on weekdays, per restaurant per day?
2. How closely do reserved guests match actual visitors, and what share of visitors are walk-ins with no booking?
3. Can a forecast of next-week visitors per restaurant have a lower MAE than the "same day last week" baseline?
4. If a restaurant assumes an adjustable 25 covers per staff, how many staff does the forecast say it needs each day, and how many days of under-staffing and over-staffing would be avoided compared with a flat roster?



\## How success is measured

1. The forecast's MAE on the hold-out period must be lower than the baseline's MAE (same day last week). Direction: down.
2. The forecast's MAPE on the hold-out period must be lower than the baseline's MAPE (same day last week). Direction: down. Closed days are excluded, because you can't divide by zero.
3. The staffing plan built from the forecast must reduce the over-staffing rate and the under-staffing rate compared with a flat roster. Direction: down. Target to be set after Phase 6, because it depends on the assumed covers per staff.



MAE (mean absolute error) is the average number of visitors the forecast is off by each day.

MAPE (mean absolute percentage error) is the same error as a percentage.





\## Status

Phase 0 (Business framing) is almost done: the stakeholder brief, KPIs, analysis questions and project plan are finished. Next: Phase 1 (Excel).



\## Folder guide

\- `docs/` : brief, KPIs, questions and project plan

\- `data/` : raw data (not uploaded to GitHub)

\- `excel/`, `sql/`, `notebooks/` : work for each phase

\- `images/` : charts and diagrams

