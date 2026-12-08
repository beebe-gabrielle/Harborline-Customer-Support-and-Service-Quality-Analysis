<img width="560" height="200" alt="image" src="https://github.com/user-attachments/assets/c0a616ce-506b-4fc2-806e-c6f1809d5dca" />


# Harborline Support | Customer Support & Service Quality Analysis

**Power BI Dashboard:** Coming soon

## Tools Used

**MySQL** – Data Profiling, Cleaning, Validation, Relational Data Preparation

**Power BI** – Data Modeling, DAX Calculations, Data Visualization, Interactive Dashboard

## Project Overview & Objectives

Harborline Support is a fictional digital service company seeking to improve the quality and efficiency of its customer support operations. Management needs greater visibility into customer response times, resolution performance, recurring support issues, and customer satisfaction to better understand where service delays and operational inefficiencies occur.

This project uses customer support data to evaluate service performance and identify opportunities to improve the customer experience.

The analysis aims to address the following business questions:

- Which customer issues generate the highest support volume?
- How do response and resolution times vary across support channels, issue categories, and priority levels?
- Where are customers experiencing delays, repeated interactions, or unresolved issues?
- What patterns exist between support performance and customer satisfaction?
- Which areas of the support process present the greatest opportunities for improvement?

# Customer Experience & Service Quality Dashboard

<img width="1213" height="687" alt="Customer_Experience_Dashboard" src="https://github.com/user-attachments/assets/e52364f9-db33-4f38-9262-7fd145c7e2df" />

## Key Insights 

The Harborline Support analysis identified several trends in ticket volume, resolution efficiency, and customer satisfaction.

**Technical issues present the greatest operational challenge.** Technical Issue was the highest-volume category, accounting for 944 tickets (22.5% of total volume), and had the longest average resolution time at 35.6 hours. The Technical Support team also averaged approximately 35 hours per resolution, suggesting that technical support processes may benefit from further investigation.

**Chat provides the fastest initial response and highest customer satisfaction.** Chat tickets received an average first response in approximately 0.5 hours, compared with 2.6–2.9 hours across other channels. Chat also had the highest average CSAT at 3.97/5, suggesting a potential relationship between responsiveness and customer experience.

**Longer resolution times are associated with slightly lower customer satisfaction.** Tickets resolved within 12 hours averaged 3.94/5 CSAT, compared with 3.81/5 for tickets requiring more than 48 hours. Although the difference is relatively small, the results suggest that resolution efficiency may contribute to customer satisfaction.

**Customer satisfaction remains relatively consistent across support teams.** Customer Care had the highest average CSAT at 3.91/5, followed by Billing & Accounts at 3.89/5 and Technical Support at 3.81/5. These differences are modest and may reflect variations in issue complexity and customer expectations.

## Recommendations 

Based on the analysis, Harborline Support could consider the following opportunities to improve operational efficiency and customer experience.

**Investigate technical support resolution processes.** Review common technical issues, escalation procedures, and troubleshooting workflows to identify potential bottlenecks. Developing standardized troubleshooting resources or improving knowledge-sharing between agents may help reduce resolution times.

**Evaluate successful practices within the Chat channel.** Chat demonstrated substantially faster initial response times and the highest customer satisfaction. Harborline could review its workflows, staffing practices, and communication methods to determine whether effective approaches can be applied to other support channels.

**Monitor resolution time alongside customer satisfaction.** Establish ongoing reporting that compares average resolution times and CSAT scores. Tracking these metrics together may help Harborline identify emerging service issues and evaluate whether process improvements correspond with changes in customer satisfaction.

**Continue improving data quality and reporting consistency.** Maintain standardized issue categories, validate ticket timestamps, and monitor missing information. Consistent data collection will support more reliable performance reporting and future analysis.

# Support Operations Overview Dashboard

<img width="1207" height="687" alt="Operational_Insights_Dashboard" src="https://github.com/user-attachments/assets/e0c12693-f6de-438a-bb72-c3dbad718c81" />

## Key Insights

Harborline Support Operations Overview dashboard highlights trends in ticket volume, response times, and resolution efficiency across issue categories, support channels, and teams.

**Technical issues account for the highest ticket volume and longest resolution times.** Technical Issue was the most common category, representing 944 of 4,200 tickets (22.5%), with an average resolution time of 35.6 hours. This suggests technical support processes may present opportunities for improving operational efficiency.

**Chat provides substantially faster first responses than other support channels.** Chat tickets received an average first response in approximately 0.5 hours, compared with 2.9 hours for Phone, 2.8 hours for Email, and 2.6 hours for Web Form. This difference highlights variation in responsiveness across communication channels.

**Technical Support has the longest average resolution time among support teams.** Technical Support averaged approximately 35 hours per resolution, compared with 24 hours for Billing & Accounts and 22 hours for Customer Care. Although Technical Support handles fewer tickets than the other teams, its longer resolution times may reflect more complex issues or additional troubleshooting requirements.

**Overall ticket resolution performance is relatively strong.** Harborline resolved or closed 83.71% of its 4,200 tickets, with an overall average resolution time of 25.22 hours and average first response time of 2.09 hours. These metrics establish a baseline for monitoring operational performance and identifying opportunities for improvement.

## Recommendations

Based on the operational analysis, Harborline Support could consider the following opportunities to improve support efficiency and service delivery.

**Investigate technical issue resolution workflows.** Review common technical problems, escalation procedures, and troubleshooting processes to identify factors contributing to longer resolution times. Standardized troubleshooting documentation and improved internal knowledge-sharing may help agents resolve recurring issues more efficiently.

**Evaluate response-time differences across support channels.** Review the processes used to manage incoming Phone, Email, and Web Form requests to identify opportunities for improving initial response times. Practices contributing to Chat's faster response performance may offer useful insights, although differences in channel workflows should be considered.

**Assess support team workloads and issue complexity.** Examine ticket assignments, issue categories, and resolution requirements across teams to better understand performance differences. This could help determine whether process improvements, additional training, or adjustments to workload distribution would improve operational efficiency.

**Establish ongoing operational performance monitoring.** Use the Power BI dashboard to regularly track ticket volume, resolution rates, first response times, and average resolution times. Monitoring these metrics over time can help identify emerging bottlenecks and evaluate the effectiveness of process improvements.

## Conclusion

The Harborline Support project demonstrates how MySQL and Power BI can be used to transform raw customer support data into meaningful operational insights. After cleaning, standardizing, and validating the dataset in MySQL, I developed two Power BI dashboards to evaluate ticket volume, response times, resolution efficiency, and customer satisfaction.

The analysis identified technical issues as the highest-volume category with the longest average resolution times, highlighting an opportunity to investigate potential workflow bottlenecks. It also revealed that Chat provided the fastest initial response times and highest customer satisfaction, while shorter resolution times were generally associated with slightly higher satisfaction scores.

Together, these findings provide a clearer understanding of Harborline's support operations and customer experience. Although further investigation would be needed to determine the underlying causes of performance differences, the results offer a foundation for improving workflows, monitoring service quality, and supporting data-driven decision-making.

Overall, this project strengthened my experience with SQL data cleaning, relational data modeling, DAX calculations, Power BI dashboard development, and translating analytical findings into actionable business recommendations.

# Data Overview

The project uses a synthetic customer support dataset containing ticket records, interaction histories, support agent information, and customer satisfaction surveys.

Raw data was imported into MySQL, where records were cleaned and validated before preparation for analysis in Power BI.

## Dataset Structure

| Table | Description |
|---|---|
| Tickets | Customer issues, priorities, channels, assignments, statuses, and resolution timestamps |
| Interactions | Customer and agent interactions associated with support tickets |
| Agents | Agent information, team assignments, and employment status |
| Surveys | Customer satisfaction scores and survey submission records |

## Data Cleaning & Quality Log

**Duplicate Records:** Identified duplicate ticket, interaction, and survey records. Investigated conflicting ticket priorities, standardized uncertain values, and removed exact duplicates.

**Formatting & Standardization:** Standardized inconsistent priority levels, support channels, and issue categories to support accurate reporting.

**Missing Values:** Converted blank fields to NULL where appropriate, preserving incomplete records without introducing unsupported information.

**Timestamp Validation:** Standardized inconsistent date formats, reviewed chronological errors, and converted validated timestamps to DATETIME fields.

**Data Integrity:** Used SQL joins to identify unmatched records between tickets, interactions, surveys, and agents. Corrected invalid agent references while preserving unmatched records for review.

## Key Data Attributes

- **Ticket Information:** ticket_id, customer_id, issue_category, priority, status, channel
- **Service Performance:** created_at, first_response_at, resolved_at
- **Customer Interactions:** interaction_id, event_at, actor_type, event_type
- **Agent Information:** agent_id, agent_name, team
- **Customer Satisfaction:** survey_id, csat_score, submitted_at, feedback_category

# Limitations

While the Harborline Support analysis provides insights into operational performance and customer satisfaction, several limitations should be considered when interpreting the results.

**Synthetic Dataset:** The analysis uses simulated customer support data rather than actual business records. Although the dataset provides an opportunity to demonstrate analytical techniques and identify operational patterns, the findings should not be interpreted as representing the performance of a real organization.

**Missing Data:** During data validation, 66 tickets were identified with missing first-response timestamps, and 22 resolved tickets lacked resolution timestamps. These records were retained in the dataset but excluded from time-based calculations when the necessary information was unavailable. Additionally, 34 survey responses were associated with tickets without valid agent assignments, limiting their inclusion in team-level comparisons.

**Customer Satisfaction Coverage:** The dataset includes 2,413 survey responses across 4,200 tickets, producing a survey-to-ticket ratio of 57.5%. Because satisfaction data is not available for every ticket, the results may not fully represent the experiences of all customers.

**Differences in Ticket Complexity:** Resolution times and customer satisfaction may be influenced by issue complexity, customer expectations, and support requirements. These factors were not fully evaluated, limiting direct comparisons between support teams and channels.

**Correlation vs. Causation:** The analysis identified associations between response times, resolution efficiency, and customer satisfaction. However, these relationships do not establish causation, and additional analysis would be necessary to determine the factors driving differences in performance.

Despite these limitations, the project demonstrates how data cleaning, validation, and business intelligence reporting can be used to identify operational trends and support informed business decisions.
