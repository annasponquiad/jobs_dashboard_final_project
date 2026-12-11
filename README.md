# Data Jobs Dashboard | Power BI

## Introduction

Having completed Luke Barousse's Power BI course, I wanted to put my newly acquired skills into practice by creating my first independently designed dashboard.

Rather than following another step-by-step tutorial, I asked AI to act as a manager, providing business questions that I would then need to translate into meaningful visuals.

I decided to focus on two main areas: job market demand and the relationship between demand and advertised salaries.

The project also gave me an opportunity to investigate data quality, challenge my initial assumptions and consider how the information presented might influence the conclusions drawn by the end user.

## Project Objectives

- Identify the most in-demand data roles in 2024.
- Understand how demand for different roles changed throughout the year.
- Compare median annual salaries across job titles.
- Explore the relationship between job demand and salary levels.
- Assess the availability of annual salary information and communicate its limitations.

## Tools and Skills Used

- Power BI Desktop
- Power Query
- DAX
- Data modelling and table relationships
- Data cleaning and validation
- Exploratory data analysis
- Interactive dashboard design
- Git, Git Bash and GitHub

## Dashboard Overview

### Page 1 – Job Market Demand

![Job Market Demand Dashboard](jobs_dashboard_final_project_page1.webp)

The first page provides an overview of the data job market throughout 2024.

I created two fixed KPI cards to display the overall number of job listings and the most in-demand role. I deliberately disabled visual interactions for these cards so that users would retain the overall market context when filtering the other visuals.

A horizontal bar chart allows users to compare demand across job titles, while a line chart shows how demand changed throughout the year.

Initially, I included numerical labels on the line chart. However, I found that these made the visual unnecessarily cluttered, particularly where several lines were close together. I removed them and retained the information within the tooltips.

**Key findings:**

- Approximately 479,000 job listings were recorded in the dataset.
- Data Engineer was the most advertised role, with approximately 129,000 listings.
- Data Analyst and Data Scientist followed, with approximately 113,000 and 98,000 listings respectively.
- Demand declined across several roles towards the end of the year, particularly between September and November, before recovering in December.

### Page 2 – Salary and Job Demand

![Salary and Job Demand Dashboard](jobs_dashboard_final_project_page2.webp)

The second page explores whether the roles with the highest demand also offer the highest median annual salaries.

My initial approach was to compare median salaries and total job counts by job title. However, during the review process, I realised that I also needed to understand how much salary information was actually available in the dataset.

This led to an additional data quality investigation, which significantly influenced the final design of this page.

**Key findings:**

| Metric | Job Title | Result |
|---|---|---:|
| Highest job demand | Data Engineer | Approx. 129,000 |
| Highest median annual salary | Senior Data Scientist | 156,000 |
| Most listings containing annual salary information | Data Analyst | 6,227 |

The role with the highest demand was not the role with the highest median salary, nor was it the role with the greatest number of listings containing annual salary information.

## Data Quality Investigation

### Annual Salary Completeness

One of the most interesting parts of this project was investigating the completeness of the annual salary column.

Before drawing conclusions from the salary data, I wanted to establish how representative the available information was.

I approached this by:

1. Inspecting the annual salary column in Power Query.
2. Checking for null values, empty strings and inconsistent data types.
3. Creating DAX measures to calculate the number of missing salary values.
4. Calculating the percentage of missing and populated salary values.
5. Creating a matrix to investigate salary completeness by job title.
6. Calculating the number of listings containing annual salary information.

The investigation revealed that only a small proportion of job listings contained annual salary figures.

For example:

| Job Title | Total Listings (Approx.) | Listings with Annual Salary | Salary Coverage (Approx.) |
|---|---:|---:|---:|
| Data Engineer | 129,000 | 3,643 | 2.8% |
| Data Analyst | 113,000 | 6,227 | 5.5% |
| Data Scientist | 98,000 | 5,065 | 5.2% |
| Senior Data Scientist | 22,000 | 1,259 | 5.7% |

Rather than removing listings with missing salaries from the report, I retained the overall job counts and introduced a clustered bar chart to distinguish between total listings and those containing annual salary information.

This allows users to understand both the overall demand for a role and the amount of data available to support salary comparisons.

It also highlights an important limitation: the median salaries describe listings with available annual salary information and may not be representative of the entire job market.

## DAX and Analytical Development

During the project, I developed measures to calculate:

- Total job count
- Median annual salary
- Count of missing annual salaries
- Count of populated annual salaries
- Percentage of missing annual salaries
- Percentage of populated annual salaries

I used functions including `COUNTROWS`, `COUNTBLANK`, `COUNT`, `DIVIDE` and `MEDIAN`.

Although I occasionally used AI to confirm DAX syntax, the analytical approach, measure requirements and visual design decisions were developed independently.

This exercise helped me better understand the importance of data granularity, filter context and selecting the correct aggregation for the question being answered.

## Dashboard Usability

To improve the user experience, I incorporated:

- Job title slicers.
- Fixed KPI cards for overall market context.
- Interactive charts and tooltips.
- Consistent formatting across both pages.
- Exact counts for listings containing annual salary information.
- Navigation buttons to move between the two report pages.

I also reconsidered several visual choices throughout the project, prioritising clarity and ease of interpretation over the number of features included.

## Challenges and Troubleshooting

### Selecting the Right Visual

When comparing total job listings with listings containing salary information, I initially considered using a field parameter to allow users to switch between the two measures.

However, I realised that a clustered bar chart would allow users to compare both values simultaneously, without requiring additional interaction.

This was a useful reminder that a more technically complex solution is not necessarily a better solution.

### Uploading the Power BI File to GitHub

When attempting to upload the completed PBIX file through GitHub's browser interface, I encountered the 25 MB file upload limit.

Rather than excluding the interactive report from my repository, I used Git Bash to:

- Clone my existing GitHub repository locally.
- Add the Power BI file to the local repository.
- Stage and commit the file.
- Push the changes to GitHub.

This allowed me to successfully publish the complete Power BI report and gain further practical experience with Git.

## Data Limitations

- The dataset covers January to December 2024 and should not be interpreted as representing current job market conditions.
- Job listing counts are used as an indicator of demand rather than a direct measure of actual hires.
- Annual salary information is missing from a substantial proportion of listings.
- Salary comparisons may be affected by differences in geography, seniority and salary reporting practices.
- The original salary figures are in USD. During this learning exercise, the report was formatted using the GBP symbol without performing currency conversion. The numerical values therefore remain in USD.

## What I Learned

Completing this project independently helped me realise that becoming proficient in Power BI is not just about knowing how to create visuals or write DAX measures.

It is also about understanding what question I am trying to answer, identifying the correct data to answer it, validating the results and communicating any limitations clearly.

One of my favourite parts of the project was investigating the completeness of the salary data. What initially appeared to be a straightforward salary comparison became an opportunity to explore data quality and improve the reliability of the information presented.

I particularly enjoyed the investigative and problem-solving aspects of the project.

## Future Improvements

If I were to expand this project, I would explore:

- Historical currency conversion using an exchange rate reference table.
- Salary comparisons by geographical location.
- Further investigation into missing salary information and potential reporting bias.
- More prominent salary coverage indicators.
- Validation of potentially duplicated or inconsistently categorised skills.
- Investigation into unexpected salary differences between contract types.

## Project Files

- [Interactive Power BI Report (.pbix)](jobs_dashboard_final_project.pbix)
- [Dashboard Preview (.pdf)](jobs_dashboard_final_project.pdf)

To explore the interactive report, download the PBIX file and open it in Power BI Desktop.

## Acknowledgements

The dataset and foundational Power BI learning exercises were provided through Luke Barousse's Power BI course.

This dashboard was independently designed as a practical application of the skills developed throughout the course.
