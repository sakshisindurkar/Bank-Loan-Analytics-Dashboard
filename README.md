# Bank Loan Analytics Dashboard 

An interactive Power BI dashboard that analyses bank loan applications,
funding, repayments and loan quality.

## Objective
To help a lender track loan performance and compare good and bad loans.

## Tools Used
- Power BI Desktop
- DAX
- Excel

## Dataset
- Source: [Source data (Excel)](bank_loan_analysis_data_new.xlsx)
- Records: 40,000 loan applications

## Dashboard Features

### Common to Both Pages
- KPI cards: total applications, funded amount, amount received,
  average interest rate and average DTI ratio
- Filters by loan purpose and grade (A to G)
- Reset Filter button
- Buttons to switch between Summary and Overview

### Summary Page
- Good vs bad loan donut charts with percentages
- Applications, funded and received amounts for good and bad loans
- Funded amount vs repayment by loan status
- Applications by loan status (Fully Paid, Current, Charged Off)
- Average interest rate charts

### Overview Page
- Monthly loan application trend
- Applications by state (map)
- Applications by term (36 vs 60 months)
- Applications by home ownership
- Applications by purpose (treemap)

![Summary page](bank_analytics_dashboard_summary.png)

![Overview page](bank_loan_analytics_overview.png)

## Key Metrics (All Loans)
| Metric | Value |
|---|---|
| Total loan applications | 40,000 |
| Total funded amount | 805.91M |
| Total amount received | 877.67M |
| Average interest rate | 14.28% |
| Average DTI ratio | 17.01% |

## Loan Quality Results (Educational Loans Only)
The majority of educational loans are GOOD loans.

| Measure | Good Loans | Bad Loans |
|---|---|---|
| Share | 88.12% | 11.88% |
| Applications | 319 | 43 |
| Funded amount | 6.11M | 847.50K |
| Amount received | 6.80M | 594.40K |

- Good loans have returned more than the amount funded.
- Bad loans have returned only about 70% of the amount funded.
- Charged Off loans have the highest average interest rate (17.61%),
  against 13.84% for Fully Paid and 13.37% for Current.

## Key Insights (All Loans)
- Debt consolidation is the largest loan purpose (18.1K applications, about 45%).
- 36-month loans make up 72.16% of applications.
- Mortgage (17,875) and rent (16,894) borrowers form most applications.
- Applications peak in August (3,676) and are lowest in November (2,482).

## Detailed Analysis

### Portfolio Performance (All Loans)
- 877.67M received against 805.91M funded, a surplus of 71.76M (108.9%).
- The average funded loan is about 20,100.

### Educational Loans Compared with All Loans
| Measure | Educational | All Loans |
|---|---|---|
| Applications | 362 (0.9%) | 40,000 |
| Received as % of funded | 106.2% | 108.9% |
| Average interest rate | 14.07% | 14.28% |
| Average DTI ratio | 16.97% | 17.01% |

### Educational Loans by Status
| Status | Applications | Funded | Received | Received % |
|---|---|---|---|---|
| Fully Paid | 184 | 3.40M | 4.23M | about 124% |
| Current | 135 | 2.71M | 2.57M | about 95% |
| Charged Off | 39 | 0.79M | 0.53M | about 67% |

Current loans are still being repaid, so their figure is not final.

### Monthly Trend (All Loans)
- The monthly average is about 3,333 applications.
- Applications fall 31% from October (3,606) to November (2,482).
- December recovers by only 6%, to 2,637.

### Borrower Profile (All Loans)
- Debt consolidation (45%) and credit card (18%) make up about 63% of applications.
- Mortgage holders are 44.7%, renters 42.2%, owners 12.1% and others 0.9%.

### Recommendations
- Review approval checks for loans likely to be charged off.
- Find out why applications drop in November and December.
- Monitor the heavy reliance on debt consolidation loans.

## How to Use
1. Download the .pbix file from the dashboard folder.
2. Open it in Power BI Desktop.
3. Use the filters and page buttons to explore.

## Author 
Sakshi Indurkar
[connect with me on LinkeDIn](https://www.linkedin.com/in/sakshiindurkar/)
Sakshi Indurkar
https://www.linkedin.com/in/sakshiindurkar/
