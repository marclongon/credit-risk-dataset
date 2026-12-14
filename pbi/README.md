# Erebor Financial Group - Credit Risk & Loan Pricing Analytics
An end-to-end financial analytics project focused on credit portfolio monitoring and risk-based loan pricing.

The fictional **Erebor Financial Group** project simulates the analytical environment of a financial institution seeking to improve credit risk management and loan pricing decisions through data-driven insights.

The solution combines business intelligence, statistical analysis, and machine learning to transform borrower and loan-level data into actionable information for financial and risk management.

The project focuses on three main analytical dimensions:
- **Portfolio Analytics:** Understanding portfolio composition, borrower profiles, loan distribution, and financial performance.
- **Credit Risk Analytics:** Evaluating default patterns, identifying risk segments, and estimating borrowers' Probability of Default (PD).
- **Loan Pricing Analytics:** Assessing pricing structures, funding cost alignment, and risk-adjusted lending rates.

To run locally, clone this repo and edit the path in  *Edit Query> "pDataFolder"*

![pDataFolder](pdatafolder.png)

**Erebor Theme:** /erebor_financial_group.json

## Business Objectives
The main objective is to demonstrate how financial analytics can support better lending decisions and portfolio management.

Key business questions addressed:
- What are the main characteristics of the credit portfolio?
- Which borrower segments present higher credit risk?
- How does default risk vary across loan purposes and borrower profiles?
- Are lending rates aligned with estimated funding costs?
- How can risk-based pricing improve portfolio management?

## Dashboard Preview
### Executive Overview
*High-level portfolio indicators and performance monitoring.*
![Portfolio Overview](overview.png)

### Loan Pricing Analysis
*Pricing breakdown, interest rates, and funding cost alignment.*
![Loan Pricing Analysis](pricing.png)

### Credit Risk Analysis
*Risk segmentation, default patterns, and borrower risk assessment.*
![Credit Risk Analysis](risk.png)

## Loan Pricing Framework
The pricing analysis explores the relationship between credit risk, funding costs, and lending rates.

The conceptual framework considers:
- Funding Cost
- Expected Credit Loss
- Operating Costs
- Target Contribution Margin

A simplified pricing framework can be expressed as: <br>
	(+) Funding Cost <br>
	(+) Expected Credit Loss (ECL) <br>
	(+) Margin <br>
	(=) Interest Rate <br>

## Dataset
The project uses the Credit Risk dataset available on Kaggle:
[Credit Risk Dataset – Kaggle](https://www.kaggle.com/datasets/laotse/credit-risk-dataset)
The dataset contains borrower characteristics, loan information, and historical loan outcomes.

Also implemented, for funding cost comparison purposes:
[Daily Treasury Rates - U.S. Department of the Treasury](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve&field_tdr_date_value=202612)

Data experimental additions to this dataset:
* **Loan terms:** Randomly generated (considering 1 to 20).
	* With loan terms was possible to create a pricing model, which gives the possibility to explore efficient ways to improve spread and also quantify funding and interest rates alignment.
* **Default days:** Randomly generated (considering loan_status == 1 and range 1 to 240).
	* This provided data for a fictional over 90 index and also stop accrual projections.
* **Risk Groups:** Based on predicted probabilities of default (ML Model available at this repo *credit_risk/2_modeling.ipynb*), arbitrarly categorized.
	* *Low Risk*: 0% to 5%
	* *Medium Risk*: Over 5% to 20%
	* *High Risk*: Over 20% to 90%
	* *Very High Risk*: Over 90% 
	* The probability of default was also factored in to create an initial proxy for ECL (Expected Credit Loss).


## Business Value
This project demonstrates how different analytical disciplines can work together to support financial decision-making.

The expected business applications include:
- Improved credit portfolio monitoring.
- Identification of higher-risk borrower segments.
- More informed credit risk assessment.
- Better understanding of pricing and funding cost relationships.
- Data-driven support for lending and portfolio strategies.

## Disclaimer
Erebor Financial Group is a fictional financial institution created for educational and portfolio demonstration purposes.

The analysis is based on a public dataset and illustrative pricing assumptions. The results do not represent actual financial institution performance, validated production credit models, or investment recommendations.

## Author
**Marcus Vinícius Longon Sobral** <br>
Senior Business & Data Analytics Professional | Financial Services | FP&A | Business Intelligence

- LinkedIn: [linkedin.com/in/marcuslongon](https://www.linkedin.com/in/marcuslongon/)
- GitHub: [github.com/marclongon](https://github.com/marclongon)

---

**Built on Trust. Driven by Growth.**