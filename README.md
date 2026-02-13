# SyriaTel Customer Churn Prediction

<img src="images/call_pic.png" alt="csr" width="950" height = "300">

## Overview
This project builds a machine learning model to predict which customers are likely to **churn** — that is, stop using SyriaTel's services in the near future.  
The goal is to give the retention and marketing teams an early warning system so they can reach out with targeted offers, better support, or plan adjustments before customers leave.

## Business and Data Understanding
**Stakeholder**: Customer retention team, marketing team, and CRM department at SyriaTel  

**Business problem**  
SyriaTel loses revenue every time a customer **churns**.  
**Churn** means a customer stops using the service — they cancel their account, switch to a competitor, or become completely inactive.  
In this dataset, the target variable `churn` is a yes/no label:  
- `True` = the customer has churned (left SyriaTel)  
- `False` = the customer is still active  

Replacing lost customers is expensive (marketing, promotions, onboarding), so preventing even a small percentage of churn can have a big financial impact.  
The company wants:  
- A reliable list of customers most likely to leave soon  
- Understandable reasons why certain customers are at higher risk  
- Not too many false alarms (we don’t want to bother loyal customers unnecessarily)

**Dataset**  
We are using a public telecom customer dataset (~3,333 records) that includes usage patterns (call minutes, number of calls), plan types (international, voicemail), customer service interactions, and whether each customer ultimately churned.  
Link/reference: commonly used churn dataset (originally inspired by telecom industry examples; exact source may vary in educational contexts).

## Modeling
- Started with a simple, interpretable logistic regression model as baseline  
- Compared it against a decision tree (non-parametric model)  
- Focused on **recall for the churn class** because missing a customer who will actually leave is far more costly than contacting someone who would have stayed anyway  
- Final model: logistic regression with class balancing and scaled features  
- Test performance: catches ~86% of actual churners (high recall), with reasonable precision (~49%)

## Evaluation
The primary business metric is **recall for churn** — we want to identify as many at-risk customers as possible.  
On unseen test data, the final model correctly flags most customers who will leave, while keeping false positives at an acceptable level for outreach campaigns.

## Conclusion
The model highlights three main risk factors:  
- Customers with many customer service calls (especially 4+)  
- Customers with an international plan  
- Customers with very high daytime usage  

**Recommendations**  
- Proactively contact customers after 3–4 service calls with priority support or small loyalty offers  
- Investigate satisfaction/pricing of the international plan — targeted improvements or discounts could help  
- Offer better daytime bundles to heavy day-time users who show other risk signals  

**Limitations**  
Some customers leave for reasons not captured in the data (better competitor offer, relocation, financial issues). The model should be monitored in production and retrained periodically as customer behavior changes.