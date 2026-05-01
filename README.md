# Fraud & Loan Risk Intelligence Dashboard (Excel)

![](Fraud_analysis_image.PNG)
---
## Project Overview

Digital banks and payment platforms process thousands of transactions daily across multiple regions. As transaction volume grows, fraud risk increases and loan exposure becomes harder to monitor in real time.
This project simulates a fraud intelligence dashboard designed for fintech. The goal is to demonstrate how a data analyst can help fraud, risk and operations teams detect threats faster, reduce losses and prioritize investigations.
The dashboard was built in Excel using a synthetic dataset representing accounts, fraud cases, loan exposure and regional activity.

## Business Problem

Fraud teams often struggle with three major challenges:

Fraud is detected too late
Investigation teams are overwhelmed by backlog
Risk exposure across regions is unclear

Without a centralized analytics view:

Fraud losses increase
Investigation becomes reactive instead of proactive
Loan portfolios become exposed to high-risk customers

The objective of this dashboard is to provide a single view of fraud risk, detection efficiency and portfolio exposure to support faster decision making.

## Key Questions This Dashboard Answers
What is the current fraud rate across the platform?
How effective is fraud detection?
Where is fraud concentrated geographically?
How large is the investigation backlog?
How much of the loan portfolio is at risk?

## Tools used

- Microsoft Excel,
- Pivot Tables,
- Power Query,
- Data cleaning and analysis
- 
## Visualization:

The report comprises of two pages:
1. Overview
2. Analytics
   
![](Fraud_Analysis_1.PNG)
![](Fraud_Analysis_2.PNG)
   
## Key metrics tracked

The dashboard monitors the most important fraud and risk KPIs:

- Fraud Rate,
- Detection Rate,
- Fraud Loan Exposure,
- Average Collection Speed,
- Portfolio at Risk,
- Confirmed vs Investigated vs Uninvestigated fraud,
- Fraud distribution by region,
- Monthly fraud trend

## Key insights discovered
1) Large Fraud Detection gap

Fraud rate: 42.1%
Detection rate: 6.3%

This reveals a major gap between fraudulent activity and detection capability. A large portion of fraud may currently be slipping through before intervention.

Business implication:
Detection models or rules may need expansion and real-time monitoring improvements.

2) Investigation backlog is very high

Uninvestigated fraud cases: 2,165
Confirmed fraud cases: 61

The number of uninvestigated cases is extremely high compared to confirmed fraud.

Business implication:
The fraud operations team may be understaffed or lacks prioritization tools. High backlog increases financial exposure and slows recovery.

3) Fraud is region-concentrated

Fraud activity is heavily concentrated in specific regions, especially:

Suwami
Bumasi

These regions dominate fraud counts and fraud rate.

Business implication:
Uniform fraud rules across all regions may not be effective. Region-based risk policies could significantly reduce fraud.

4) Loan portfolio exposure exists

Fraud loan exposure: ₦822,741
Portfolio at risk: 3.5%

This shows that fraudulent or risky accounts are already affecting loan exposure.

Business implication:
Loan approval and monitoring processes may need stronger fraud integration.

5) Certain phone models appear repeatedly in fraud cases

Some phone models appear more frequently in fraud activity.

Business implication:
Device fingerprinting and device-risk scoring could improve detection.

## Recommendations
1) Improve fraud detection coverage

Set a target to increase detection rate from 6% → 20%+ by:

Expanding rule-based alerts
Using device and region risk scoring
Implementing real-time monitoring dashboards

2) Prioritize investigation backlog

Create a fraud prioritization system based on:

Transaction value
Loan exposure
Region risk score

This helps investigators focus on high-impact cases first.

3) Introduce region-based risk policies

High-risk regions should have:

Stricter transaction thresholds
Extra identity verification
Real-time alerts for suspicious behavior
4) Integrate fraud signals into lending decisions

Before loan approval:

Check fraud risk score
Flag suspicious device patterns
Apply stricter limits for high-risk profiles

This reduces loan portfolio exposure.

5) Build a real-time fraud monitoring culture

Provide daily fraud reporting dashboards for:

Fraud team
Risk team
Operations leadership

This enables faster intervention and better coordination.

## Conclusion

This project demonstrates how data analytics can support fraud detection, risk monitoring and operational decision making in a fast-growing fintech environment.
