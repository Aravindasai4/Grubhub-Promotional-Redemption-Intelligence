# Grubhub | Promotional Redemption Intelligence

## Project Overview

This project investigates promotional redemption difficulties reported by Grubhub customers and examines their relationship with customer satisfaction, churn intent and customer support contact.

Using approximately 1.69 million publicly available food delivery application reviews, the project combines Python, SQL, AI-assisted text classification and Power BI to transform unstructured customer feedback into actionable business intelligence.

## Business Objectives

- Identify the most frequently reported promotional redemption problems.
- Determine where these problems occur in the customer journey.
- Evaluate their association with customer ratings, churn intent and support contact.
- Benchmark promotion-related customer feedback across Grubhub, DoorDash and Uber Eats.
- Develop evidence-based recommendations for product and customer experience teams.

## Tools and Technologies

- Python: Data cleaning, text processing and automation.
- Pandas: Data manipulation and exploratory analysis.
- DuckDB and SQL: Business intelligence queries and analytical aggregation.
- OpenAI API: Structured classification of unstructured customer reviews.
- Power BI and DAX: Interactive reporting and KPI development.
- Git and GitHub: Project documentation and version control.

## Dataset

| Metric | Records |
|---|---:|
| Original reviews | 1,694,581 |
| Cleaned reviews | 1,694,528 |
| Grubhub reviews | 191,321 |
| Uber Eats reviews | 866,067 |
| DoorDash reviews | 637,140 |
| Grubhub promotional candidates | 2,778 |

The project uses existing secondary data rather than synthetic customer records.

## Analytical Methodology

1. Inspected and cleaned the original review dataset.
2. Conducted word frequency, phrase frequency, keyword context and co-occurrence analysis.
3. Developed a keyword-based screening methodology to identify promotion-related candidate reviews.
4. Classified 2,778 Grubhub candidate reviews using an AI-assisted structured classification pipeline.
5. Implemented batch processing, error logging, evidence verification and resumable processing.
6. Developed a modular analytical dataset supporting future human classification corrections.
7. Conducted SQL-based business analysis, including Pareto analysis, customer journey mapping and business impact assessment.
8. Benchmarked promotion-related review frequency and customer ratings across competing applications.
9. Developed a four-page interactive Power BI report.

## Executive Summary

Of the 2,778 Grubhub promotion-related candidate reviews, 1,465 were classified as reported redemption failures, 976 as non-failures and 337 as uncertain.

Reviews classified as redemption failures had an average rating of 1.76 out of 5, compared with 3.06 for non-failure candidate reviews.

Among the reported failure reviews, 24.57% expressed churn intent and 24.30% mentioned customer support contact.

### Key Findings

**1. Promotional failures are concentrated in a small number of categories.**

Failed-to-apply promotions and eligibility restrictions account for 64.03% of classified failure reviews. The four largest failure categories account for 82.25%.

**2. Checkout is the largest identified problem area.**

Checkout accounts for 674 reported failures, representing 46.01% of all classified failure reviews. Promotions failing to apply at checkout account for 293 reviews.

**3. Complaint volume and severity differ.**

Contradictory promotional instructions have the highest reported churn intent proportion at 51.43% and the lowest average rating at 1.26. However, this category contains only 35 reviews.

**4. Post-order problems warrant further investigation.**

Among post-order failure reviews, 58.64% mention customer support contact and 34.57% express churn intent.

**5. Competitive differences are visible.**

Grubhub has the highest frequency of promotion-related candidate reviews per 1,000 reviews.

| Application | Candidates per 1,000 reviews | Candidate average rating |
|---|---:|---:|
| Grubhub | 14.52 | 2.24 |
| Uber Eats | 11.61 | 1.96 |
| DoorDash | 5.82 | 2.39 |

Uber Eats has the highest proportion of low-rated reviews among promotion-related candidates, at 73.18%.

## Business Recommendations

### Improve promotional eligibility transparency

Display minimum order requirements, participating merchants, expiration dates and account eligibility before customers reach checkout.

### Investigate checkout redemption failures

Prioritize investigation of promotional application problems at checkout because this is the largest identified concentration of reported failures.

### Standardize promotional instructions

Ensure consistency between promotional notifications, offer descriptions, checkout messages and customer support guidance.

### Improve post-order resolution

Investigate clearer discount explanations, promotional adjustment processes and customer support escalation pathways.

### Establish ongoing promotional monitoring

Develop operational metrics for redemption attempts, successful redemptions, rejection reasons, support escalation and customer retention. Transaction-level data would be required to measure these outcomes accurately.

## Power BI Report

The report contains four analytical pages:

1. Executive Overview
2. Customer Journey & Business Impact
3. Competitive Intelligence
4. Methodology & Data Quality

## Data Quality and Limitations

- All 2,778 classification records have unique review identifiers.
- Extracted evidence matched original review text in 97.19% of records.
- A total of 415 records were flagged for further review.
- Independent human validation remains incomplete.
- AI-generated confidence scores are self-reported and are not calibrated accuracy estimates.
- Keyword screening may exclude relevant reviews or include unrelated complaints.
- Detailed AI classification was performed only on Grubhub reviews.
- Customer reviews do not represent all customers or transactions.
- Reported churn intent does not establish actual customer churn.
- Observed relationships do not establish causation.

This project is an independent exploratory portfolio analysis and is not affiliated with Grubhub, DoorDash or Uber Eats.

## Future Enhancements

Future work could include completing independent human validation, applying equivalent classification methods to competing applications and incorporating transaction-level promotional redemption data.