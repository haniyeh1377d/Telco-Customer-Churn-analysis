# Telco Customer Churn Analysis

Exploratory analysis of customer churn for a telecom company: who cancels, how contract type, tech support and monthly charges relate to churn, and whether comparing average charges alone is a reliable result.

## Dataset
| Item | Value |
|---|---|
| Name | Telco Customer Churn (IBM sample data) |
| Source | https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv |
| Size | 7,043 customers, 21 columns |
| Target | `Churn` (Yes / No) |

The CSV is not included in this repository. Download it from the link above and put it in the `data/` folder as `data/Telco-Customer-Churn.csv`.

## Tasks covered
| # | Task | Notebook section |
|---|---|---|
| 1 | Data quality: missing values, duplicates, invalid entries, cleaning | 1 |
| 2 | Number of churned vs. active customers | 2 |
| 3 | Contract type vs. churn | 3 |
| 4 | Customers with tech support vs. the rest | 4 |
| 5 | Do higher monthly charges mean more churn? (with statistical tests) | 5 |
| 6 | At least three charts (7 included) | throughout |
| 7 | Three features most related to churn, with justification | 7 |
| - | Analytical challenge: is comparing mean charges enough when group sizes differ? | 5 |

## Methods
- **Cleaning:** type check, NaN and duplicate check, conversion of the text column `TotalCharges` to numeric.
- **Categorical vs. churn:** chi-square test and Cramér's V.
- **Numeric vs. churn:** Welch t-test, Mann-Whitney U, Cohen's d, bootstrap 95% confidence interval, point-biserial correlation.
- **Confounder check:** churn rate by charge quartile within each contract type.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook
```
Open `telco_churn_analysis.ipynb`, then *Kernel > Restart & Run All*. The notebook mixes Markdown explanations, code, tables and charts in one file and is already executed once, so outputs are visible before running. If your data is elsewhere, edit the `DATA` path in the setup cell.

## Key findings
- **Cleaning:** no NaN values and no duplicates. 11 blank `TotalCharges` values all belong to customers with `tenure = 0` (new, not yet billed), so they were set to 0 instead of being dropped.
- **Churn:** 1,869 customers churned (26.5%) and 5,174 are active (73.5%).
- **Contract:** churn is 42.7% for month-to-month, 11.3% for one-year and 2.8% for two-year contracts (Cramér's V = 0.41).
- **Tech support** (used as a proxy, since the data has no support-call count): among internet customers, churn is 15.2% with tech support and 41.6% without.
- **Monthly charges:** churned customers pay about 13.2 USD more (74.4 vs 61.3; 95% CI 11.8 to 14.6; Cohen's d = 0.45). The price link persists inside each contract type, but contract is the stronger driver.
- **Top three features:** Contract (V = 0.41), tenure (|r| = 0.35) and internet service type (V = 0.32; fiber optic 41.9% churn vs. DSL 19.0%).
- **Challenge answer:** comparing means alone is not reliable. Group sizes and variances differ and charges are not normal, so use Welch and Mann-Whitney tests, report effect size and a confidence interval, and check confounders.

## Limitations
- All results are associations, not proof of cause.
- `TechSupport` is a subscription flag, not a count of support contacts.
- A predictive model (for example logistic regression) would be the next step to measure each feature while holding the others fixed.

## Files
| File | Purpose |
|---|---|
| `telco_churn_analysis.ipynb` | Full analysis (Markdown, code, tables, charts) |
| `requirements.txt` | Python packages |
| `data/README.md` | Where to put the CSV |
| `.gitignore` | Keeps raw data and caches out of git |
