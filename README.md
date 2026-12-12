An actuarial life insurance premium calculator using financial mathematics.
# Life Insurance Premium Calculator Using Financial Mathematics

## Project Overview

This project presents a Python-based actuarial model for calculating net and gross annual premiums for term life insurance policies.

## Objectives

- Calculate annual and multi-year survival probabilities.
- Apply present value and discounting techniques.
- Calculate the expected present value of insurance benefits.
- Estimate net premiums using the equivalence principle.
- Calculate gross premiums using a fixed annual expense.
- Analyse the impact of age, interest rate and policy term on premiums.

## Mathematical Concepts

- Mortality and survival probabilities
- Time value of money
- Expected present value
- Equivalence principle
- Net and gross premium calculations
- Sensitivity analysis

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Example Input

| Parameter | Value |
|-----------|-------|
| Customer age | 25 years |
| Sum assured | LKR 5,000,000 |
| Policy term | 5 years |
| Annual interest rate | 5% |

## Example Output
----- LIFE INSURANCE PREMIUM REPORT -----
Customer Age: 25
Sum Assured: LKR 5000000
Policy Term: 5 years
Interest Rate: 5.0 %
-----------------------------------------
EPV of Benefits: LKR 29805.3
EPV of Premiums Factor: 4.535628
Net Annual Premium: LKR 6571.37
Annual Expense: LKR 800
-----------------------------------------
Gross Annual Premium: LKR 7371.37
-----------------------------------------

## Calculator Outputs

- Expected present value of benefits
- Expected present value premium factor
- Net annual premium
- Annual expense
- Gross annual premium

## Visualisations

The project includes graphs analysing the impact of:

- Customer age
- Annual interest rate
- Policy duration

## Model Assumptions

- Hypothetical mortality rates
- Annual premium payments in advance
- Death benefit payments at the end of the year of death
- Constant annual interest rate
- Fixed annual expense of LKR 800

## How to Run

1. Download the Jupyter notebook (.ipynb).
2. Upload the notebook to Google Colab.
3. Run all cells in order.
4. Change the calculator inputs to evaluate different policies.

## Limitations

This is a simplified educational model. It excludes taxes, commissions, profit margins and policy lapses.

The mortality rates are hypothetical and are not intended for commercial insurance pricing.

## Future Improvements

- Incorporate official mortality tables.
- Introduce more detailed expense models.
- Develop additional insurance policy types.
- Build a web-based calculator.

## Author

JANUDI ETHMINI

Financial Mathematics Undergraduate | SLIIT
