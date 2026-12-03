# Project 3: Customer Segmentation, Retention Modeling, and Marketing Allocation

## Research question

How can household transaction behavior be used to identify customer segments, predict future return, and allocate a fixed $1,000,000 marketing budget?

## Executive summary

This project analyzes 75,000 transaction records to identify customer segments, predict future household return, and recommend a $1,000,000 marketing allocation.

Using January–September 2017 as the feature period and October–December 2017 as the holdout period, 2,328 households were eligible for analysis. Overall, 85.7% of households returned during the holdout period.

The analysis identified four meaningful customer segments:

- Core Loyal Customers: 929 households with a 95.2% return rate
- Promotion-Driven Loyal Customers: 348 households with a 96.8% return rate
- Occasional Higher-Basket Customers: 422 households with a 78.0% return rate
- Low-Engagement At-Risk Customers: 629 households with a 70.9% return rate

Three PCA components explained 81.8% of behavioral variation. A four-cluster k-means solution was selected based on cluster separation, stability, size, and business usefulness. The PCA logistic model achieved a ROC-AUC of 0.833 and was selected for probability ranking because it avoided the severe multicollinearity found in the original behavioral model.

The recommended budget allocation gives the largest share to Occasional Higher-Basket Customers because they have meaningful value and room to increase engagement.

## Marketing budget allocation

| Segment | Allocation |
|---|---:|
| Occasional Higher-Basket Customers | $400,000 |
| Core Loyal Customers | $250,000 |
| Promotion-Driven Loyal Customers | $200,000 |
| Low-Engagement At-Risk Customers | $150,000 |
| **Total** | **$1,000,000** |

## View the complete report

[Open the rendered HTML report](https://fawaaz-ahamed.github.io/Project3_Customer_Segmentation/project3_report_cleaned.html)

## Repository contents

- `project3_report_cleaned.qmd` — Quarto source file
- `project3_report_cleaned.html` — rendered HTML report
- `Project3_Customer_Segmentation.Rproj` — RStudio project file
