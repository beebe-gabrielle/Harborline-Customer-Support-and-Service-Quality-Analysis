<img width="560" height="300" alt="image" src="https://github.com/user-attachments/assets/3696a6da-82bd-479d-870b-3bf711dcb767" />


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

## Data Overview

The project uses a synthetic customer support dataset containing ticket records, interaction histories, support agent information, and customer satisfaction surveys.

Raw data was imported into MySQL, where records were cleaned and validated before preparation for analysis in Power BI.

### Dataset Structure

| Table | Description |
|---|---|
| Tickets | Customer issues, priorities, channels, assignments, statuses, and resolution timestamps |
| Interactions | Customer and agent interactions associated with support tickets |
| Agents | Agent information, team assignments, and employment status |
| Surveys | Customer satisfaction scores and survey submission records |

### Data Cleaning & Quality Log

**Duplicate Records:** Identified duplicate ticket, interaction, and survey records. Investigated conflicting ticket priorities, standardized uncertain values, and removed exact duplicates.

**Formatting & Standardization:** Standardized inconsistent priority levels, support channels, and issue categories to support accurate reporting.

**Missing Values:** Converted blank fields to NULL where appropriate, preserving incomplete records without introducing unsupported information.

**Timestamp Validation:** Standardized inconsistent date formats, reviewed chronological errors, and converted validated timestamps to DATETIME fields.

**Data Integrity:** Used SQL joins to identify unmatched records between tickets, interactions, surveys, and agents. Corrected invalid agent references while preserving unmatched records for review.

### Key Data Attributes

- **Ticket Information:** ticket_id, customer_id, issue_category, priority, status, channel
- **Service Performance:** created_at, first_response_at, resolved_at
- **Customer Interactions:** interaction_id, event_at, actor_type, event_type
- **Agent Information:** agent_id, agent_name, team
- **Customer Satisfaction:** survey_id, csat_score, submitted_at, feedback_category

## Customer Support Dashboard

*Dashboard development in progress.*

## Key Insights

*To be completed following Power BI analysis.*

## Recommendations

*To be developed from validated dashboard findings.*

## Conclusion

*To be completed after the analysis and recommendations are finalized.*
