# Data Analytics Portfolio

**Merlin Mirley Moreno Palacios** | M.A. Economic Policy, University of Siegen

Applied data projects that combine web scraping, econometrics and machine learning,
from raw data collection to business-relevant conclusions.

## Projects

| Project | Focus | Tools |
|---|---|---|
| [Credit Card Fraud Detection](credit-card-fraud-detection/) | Classification with extreme class imbalance | Python, scikit-learn, XGBoost |
| [FlixBus Dynamic Pricing](Flixbus/) | Panel econometrics (fixed effects, instrumental variables) | Python, linearmodels, R |
| [Ryanair Price Analysis](Ryanair/) | Web scraping and exploratory price analysis | Python, Selenium, pandas |

---

## Credit Card Fraud Detection

**Question:** Can a model reliably detect fraud when only 0.17% of transactions are fraudulent?

**Approach:** Compared Logistic Regression, Random Forest and XGBoost on 283,726 transactions,
using class weights to handle the imbalance and fraud-class metrics (precision, recall, F1)
instead of accuracy.

**Results:**
- XGBoost achieved the best balance: **75 of 95 frauds detected (recall 79%) with only
  6 false alarms (precision 93%)** among more than 56,000 legitimate transactions
- Logistic Regression detected 8 more frauds but generated 1,389 false alarms
- Best area under the Precision-Recall curve: XGBoost (0.822)

---

## FlixBus Dynamic Pricing

**Question:** How do bus fares respond to seat availability and time to departure?

**Approach:** Built a panel dataset from web-scraped FlixBus data and estimated fixed-effects
and instrumental-variable models, following the methodology of *"Dynamic Pricing and Seat
Availability in Intercity Transport Markets"*.

**Results:**
- Fares vary systematically with days to departure, following a non-linear pattern
- Pricing differs substantially across routes
- Results were replicated in R: fully consistent for the main fare variable

---

## Ryanair Price Analysis

**Question:** How do flight prices change across routes and booking horizons?

**Approach:** Built a custom web scraper with Selenium, then cleaned and standardised
9,258 observations, including currency conversion from EUR, GBP and MAD.

**Results:**
- Most fares are below 100 EUR, with more than 3,000 observations below 50 EUR
- Longer flights tend to be more expensive, although the relationship is not linear
- Price levels and volatility differ clearly between routes

---

## Skills

**Programming:** Python (pandas, NumPy, scikit-learn, XGBoost, linearmodels), R, SQL
**Methods:** Machine learning, panel econometrics, web scraping, data cleaning, feature engineering
**Visualisation:** Matplotlib, Seaborn, Power BI
**Tools:** Git, GitHub, Jupyter

---

## Author

Merlin Mirley Moreno Palacios
04/2026
