# Call-Center-CSAT-Analytics
End-to-end Call Center and Customer Satisfaction Analytics project using MySQL, SQL, DAX and Power BI to evaluate 5,000 customer interactions and derive actionable business insights.
# Call Center Performance & Customer Satisfaction Analytics

## Project Overview

An end-to-end data analytics project focused on evaluating call center operational performance, customer satisfaction, agent efficiency and service quality using MySQL and Power BI.

The project analyzes 5,000 customer interactions to identify service gaps, understand customer behavior and provide actionable business recommendations.

## Business Objectives

- Analyze daily call volume and peak calling hours.
- Evaluate call answering and issue resolution rates.
- Identify the most common reasons for customer calls.
- Compare agent performance and response times.
- Measure customer satisfaction and identify improvement opportunities.
- Develop interactive dashboards for business decision-making.

## Tools and Technologies

- **MySQL:** Data extraction, cleaning and transformation
- **SQL:** Exploratory data analysis and KPI calculations
- **Power BI:** Interactive dashboards and visualization
- **Power Query:** Data validation and transformation
- **DAX:** Dynamic measures and business KPIs
- **PowerPoint:** Business presentation
- **GitHub:** Project documentation and version control

## Dataset Overview

| Attribute | Details |
|---|---|
| Total records | 5,000 |
| Original columns | 10 |
| Columns after feature engineering | 17 |
| Analysis period | January–March 2021 |
| Agents | 8 |
| Call topics | 5 |
| CSAT rating scale | 1–5 |

## Data Cleaning and Feature Engineering

During the initial MySQL import, 946 unanswered calls were skipped due to issues associated with missing values.

The issue was identified through record count validation and call status analysis. The complete dataset was restored while preserving meaningful NULL values.

Additional transformations included:

- Standardization of column names
- Correction of data types
- Primary key creation and duplicate validation
- Preservation of missing satisfaction ratings and response times
- Extraction of call day, month and hour
- Conversion of talk duration into seconds and minutes
- Response time categorization
- Customer satisfaction categorization
- Creation of an analysis-ready SQL view

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Calls | 5,000 |
| Answered Calls | 4,054 |
| Unanswered Calls | 946 |
| Answer Rate | 81.08% |
| Overall Resolution Rate | 72.92% |
| Average CSAT | 3.40 / 5 |
| CSAT Percentage | 49.90% |
| Average Response Time | 67.52 seconds |
| Average Talk Duration | 3.75 minutes |
| Dissatisfied Calls | 813 |

## Dashboard 1 — Call Center Performance

![Call Center Performance](Dashboard%201.webp)

This dashboard focuses on operational performance, call volume trends, call answer distribution, call topics, agent response times and peak calling hours.

## Dashboard 2 — Customer Satisfaction Analytics

![Customer Satisfaction Analytics](Dashboard%202.webp)

This dashboard evaluates customer satisfaction distribution, agent-wise CSAT, response time categories, issue resolution and agent performance.

Both dashboards include interactive date, agent, topic and call status filters.

## Key Business Insights

- 18.92% of incoming calls went unanswered.
- 72.92% of all incoming calls were successfully resolved.
- Only 49.90% of rated interactions received a satisfaction rating of 4 or 5.
- Streaming was the most frequent call topic, generating 1,022 calls.
- Peak call volume occurred between 1 PM and 2 PM, with 594 calls.
- Becky recorded the lowest average response time of 65.33 seconds.
- Joe recorded the highest average response time of 70.99 seconds.
- Martha achieved the highest average CSAT rating of approximately 3.47 out of 5.
- A total of 813 rated interactions were classified as dissatisfied.
- Response time and issue resolution alone did not explain differences in customer satisfaction.

## Business Recommendations

- Optimize agent scheduling during peak calling hours.
- Introduce callback facilities to reduce missed customer interactions.
- Improve self-service resources for frequently reported customer issues.
- Conduct targeted agent training and service quality reviews.
- Investigate additional factors influencing customer satisfaction.
- Monitor answer rates, resolution rates and CSAT regularly.

## Project Workflow

Raw Dataset → MySQL Data Cleaning → Feature Engineering → SQL Exploratory Analysis → Power BI Data Model → DAX Measures → Interactive Dashboards → Business Insights

## Project Deliverables

- Original and cleaned datasets
- SQL scripts
- Power BI report (.pbix)
- Dashboard screenshots
- Detailed analytical report (PDF)
- Project presentation (PPTX)

## Limitations and Future Scope

An alternative call center dataset was used for this project. Geographic location and communication channel fields were unavailable, so state-wise and channel-wise analyses could not be performed.

Future improvements could include geographic analysis, omnichannel customer service analysis, customer feedback text analysis and call volume forecasting.

## Conclusion

This project demonstrates practical skills in SQL, data cleaning, exploratory data analysis, DAX, Power BI dashboard development and business problem-solving.

The analysis provides actionable insights to support operational efficiency and customer experience improvement.
