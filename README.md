# Meesho-COD-RTO-Business-Analysis
End-to-end COD and RTO business analysis using Power BI, DAX and Power Query.

## Project Overview

This project focuses on analysing Cash on Delivery (COD) orders and Return to Origin (RTO) performance using Microsoft Power BI.
The objective is to identify the key factors contributing to RTO, understand delivery performance, evaluate financial impact and recommend strategies to reduce COD RTO.
The business case aims to reduce the COD RTO rate from a 28% baseline to a target of 22%.

## Project Highlights
- Analysed 6,000 orders across customer, payment and shipment datasets.
- Identified COD RTO rate of 22.97% compared with prepaid RTO of 2.17%.
- Evaluated delivery partner performance across city types.
- Developed financial scenarios for three RTO reduction strategies.
- Built a four-page interactive Power BI dashboard.

## Business Problem

High Return to Origin rates create additional logistics costs, operational inefficiencies and revenue challenges.

The analysis investigates:

- COD versus prepaid RTO performance.
- State-wise and city-type RTO patterns.
- Delivery partner performance.
- New versus repeat customer behaviour.
- Product category and order price patterns.
- Delivery delays and failure reasons.
- Estimated financial impact of potential business interventions.

## Project Objectives

1. Analyse order and shipment performance.
2. Identify customer and geographical factors associated with RTO.
3. Compare delivery partner performance.
4. Calculate RTO-related financial impact.
5. Evaluate potential RTO reduction strategies.
6. Develop actionable business recommendations.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and reporting |
| Power Query | Data preparation and transformation |
| DAX | Measures, KPIs and financial calculations |
| Data Modelling | Relationships between datasets |
| Excel / CSV | Source data |

## Dataset Description

The project uses three datasets:

**1. Orders**
- Order ID
- Order Date
- Customer ID
- Category
- Order Amount
- Payment Type
- Customer Type
- Sale Period

**2. Customers**
- Customer ID
- City
- State
- City Type

**3. Shipments**
- Order ID
- Delivery Partner
- Promised Date
- Attempt Date
- Days Late
- Delay Group
- Delivery Status
- Failure Reason

## Data Model

The report uses relationships between the three datasets:

- Customers (1) → Orders (*)
- Orders (1) → Shipments (1)

The model supports analysis across customer, order and shipment dimensions.

## Dashboard Preview

### 1. Executive Overview
[![Executive Overview](Dashboard_Screenshots/1_Executive_Overview.png)](Dashboard_Screenshots/1_Executive_Overview.png)

### 2. Delivery Partner Analysis
[![Delivery Partner Analysis](Dashboard_Screenshots/2_Delivery_Partner_Analysis.png)](Dashboard_Screenshots/2_Delivery_Partner_Analysis.png)

### 3. Customer & Order Analysis
[![Customer & Order Analysis](Dashboard_Screenshots/3_Customer_Order_Analysis.png)](Dashboard_Screenshots/3_Customer_Order_Analysis.png)

### 4. Financial Impact
[![Financial Impact](Dashboard_Screenshots/4_Financial_Impact.png)](Dashboard_Screenshots/4_Financial_Impact.png)

## Dashboard Pages
### 1. Executive Overview
Provides a high-level summary of business performance.

Key metrics:
- Total Shipped Orders
- RTO Orders
- Overall RTO %
- COD RTO %
- RTO Cost
- Delivered GMV

Visualisations:
- RTO rate by payment type
- Monthly COD RTO trend
- Delivery status distribution
- State-wise RTO rate

### 2. Geographic & Delivery Partner Analysis

Evaluates geographical and delivery partner performance.

Visualisations:
- State-wise RTO performance
- Delivery partner performance
- Delivery partner versus city type matrix
- Delivery outcomes by partner

### 3. Customer & Order Analysis

Examines customer and order characteristics associated with RTO.

Visualisations:
- New versus repeat customer RTO
- Category-wise RTO
- Price-range analysis
- Delivery failure reasons
- Delivery delay analysis

### 4. Financial Impact & Recommendations

Evaluates historical RTO costs and potential business interventions.

Key components:
- Baseline RTO cost
- COD RTO performance against the 22% target
- Delivery partner optimisation scenario
- WhatsApp confirmation scenario
- COD-to-prepaid conversion scenario

## Key Business Findings

Based on the original dataset analysis:

| Metric | Result |
|---|---:|
| Total Orders | 6,000 |
| RTO Orders | 1,072 |
| Overall RTO Rate | 17.87% |
| COD Orders | 4,528 |
| COD RTO Orders | 1,039 |
| COD RTO Rate | 22.97% |
| Prepaid Orders | 1,472 |
| Prepaid RTO Rate | 2.17% |
| Estimated RTO Cost | ₹1,07,200 |

## Financial Scenario Analysis

Three potential strategies were evaluated:

1. **Delivery Partner Optimisation:** Compare delivery partner performance within similar city types.
2. **WhatsApp Confirmation:** Estimate the potential impact of confirming new customer COD orders.
3. **COD-to-Prepaid Conversion:** Estimate the potential impact of encouraging COD customers to choose prepaid payment.

The scenario estimates use historical performance and assumed intervention effectiveness. They represent potential savings, not actual realised savings.

The three strategies may affect overlapping orders and should not be combined into a single savings forecast without further overlap analysis.

## Business Recommendations

- Review delivery partner performance within comparable city types.
- Introduce order confirmation for new COD customers.
- Encourage suitable customers to convert COD orders to prepaid.
- Investigate states with higher RTO costs.
- Monitor monthly COD RTO against the 22% business target.
- Use delivery delay and failure-reason insights to improve operations.

## Conclusion

This project demonstrates the use of Power BI, Power Query and DAX to transform operational datasets into business insights.

The analysis provides a structured approach to understanding COD RTO, evaluating financial impact and identifying potential operational improvements.

## Project Files

- Power BI dashboard (.pbix)
- Dashboard screenshots
- Project documentation
- Dataset information

## Project Documentation

[Download the Complete Business Analysis Documentation](Documentation/Meesho_COD_RTO_Business_Analysis_Documentation.pdf)

## Disclaimer

This is a business-analysis portfolio project. Financial scenario results are estimates based on stated assumptions and historical dataset performance. They should not be interpreted as guaranteed savings or actual company financial results.
