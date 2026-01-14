# COD Crisis or Competitive Advantage?
An In-Depth Sentiment & Risk Analysis of Shopee’s Cash on Delivery System

## Project Overview
Cash on Delivery (COD) is one of the most popular payment methods in Indonesian e-commerce.
Despite its popularity, COD often triggers customer dissatisfaction due to operational issues, system misunderstandings, and communication gaps.

### This project analyzes user reviews related to COD to:
•	Understand overall customer sentiment
•	Identify dominant complaint types
•	Validate which issues pose the highest business risk
•	Provide data-driven business recommendations

## Business Questions
This analysis is designed to answer the following key questions:
1.	What are the most frequent COD-related complaints?
2.	How is overall user sentiment toward COD distributed?
3.	Which complaint types represent the highest risk based on low review scores?
4.	Is COD a system problem, or an execution & communication problem?

## Dataset Description
•	Source: Shopee user reviews related to COD transactions
•	Size: ~1,000+ reviews
•	Key Fields:
    o	Score (1–5)
    o	Sentiment Score (Negative / Neutral / Positive)
    o	Complaint Type (Aplikasi, Kurir, Seller, Sistem COD, dll.)
    o	Content (user review text)


## Data Preparation & Feature Engineering
•	Text cleaning and normalization
•	Sentiment labeling based on review score:
    o	Score ≤ 2 → Negative
    o	Score = 3 → Neutral
    o	Score ≥ 4 → Positive
•	Semi-manual complaint type classification for business interpretability
•	Data aggregation using Pivot Tables

## Image of Read Collom with Python
![Cleaning - baca kolom content](https://github.com/user-attachments/assets/71197ba5-a47b-49f6-ae52-a4dbdef8c281)

## Image of Add Sentiment Table, Date, and Time with Excel
<img width="490" height="343" alt="Tabel sentiment score" src="https://github.com/user-attachments/assets/308039f8-533c-4269-a365-a74ff9b6ec42" />
<img width="453" height="343" alt="date to time" src="https://github.com/user-attachments/assets/30b42860-527a-4fb6-9169-e45a7117726a" />
<img width="453" height="422" alt="Time" src="https://github.com/user-attachments/assets/7ecdc406-3742-4c8e-bf69-9649c63aae65" />

## Analysis & Visualization
The analysis was conducted using Microsoft Excel, leveraging:
  •	Pivot Tables
  •	Pivot Charts
  •	Slicers for interactivity
### Key Visualizations:
  •	Most Frequent COD Complaint Types
  •	Overall User Sentiment Toward COD
  •	Percentage Distribution of COD Problems
  •	Top Severe Complaints (Score ≤ 2)

## Key Findings
•	“Perlu Review” accounts for ~48% of all severe complaints (score ≤ 2)
•	Negative sentiment outweighs positive sentiment in COD-related reviews
•	System COD issues exist, but are not the primary driver of severe dissatisfaction
•	Major risks stem from:
o	Poor user understanding
o	Operational execution gaps
o	Inconsistent communication between system, seller, and courier

## Severity Validation (Risk Analysis)
To avoid misleading conclusions based solely on frequency:
•	A severity filter (Score ≤ 2) was applied
•	This validated which complaint types represent real business risk, not just noise
Result:
Frequent issues and severe issues align strongly around “Perlu Review,” confirming it as the primary risk driver.

## Tools & Skills Demonstrated
•	Microsoft Excel (Pivot Table, Dashboard, Slicers)
•	Sentiment analysis (rule-based)
•	Risk validation using severity filtering
•	Business-oriented data storytelling
•	Analytical thinking & decision support

## Conclusion
COD is not inherently a flawed payment system.
The primary issue lies in how the system is communicated and executed, rather than the COD mechanism itself.
With better education, clearer policies, and improved operational alignment, COD can remain a competitive advantage rather than a reputational risk.

## Notes
This project focuses on business insight and decision support, not advanced NLP modeling.
Future improvements may include:
•	Automated text classification (Python / NLP)
•	Topic modeling
•	Sentiment validation using machine learning

## Dashboard
<img width="888" height="501" alt="Dashboard" src="https://github.com/user-attachments/assets/da463ccb-a455-461e-9cef-8185b3eee249" />

## Author: Irzaqul Arivin







