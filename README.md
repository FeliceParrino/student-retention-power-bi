# Student Retention Analytics with Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Analytics-F2C811?logo=powerbi&logoColor=000000)
![Data Modelling](https://img.shields.io/badge/Data%20Model-Star%20Schema-4B53BC)
![Analytics](https://img.shields.io/badge/Analytics-Descriptive%20%7C%20Diagnostic%20%7C%20Prescriptive-2E8B57)
![Status](https://img.shields.io/badge/Status-Completed-success)

A Business Intelligence project designed to support the early identification of students who may require additional academic support.

The solution uses Power BI to transform student performance and engagement data into an interactive dashboard. It combines data cleaning, dimensional modelling, DAX measures, risk segmentation and visual analytics to support evidence-based decision-making in higher education.

## Dashboard Overview

![Student Retention Analytics dashboard](screenshots/dashboard-overview.png)

The dashboard provides an overview of student performance, attendance, engagement and risk indicators.

The principal KPIs are:

- 1,000 students analysed
- 89.88% average attendance
- 51.70% pass rate
- 147 students classified as high risk

Users can filter the analysis by attendance category, final result, risk level, engagement level, internet access, lunch type, gender and age.

## Project Objectives

The project was developed to:

- monitor student performance and engagement;
- identify students who may require early intervention;
- compare academic outcomes across different student groups;
- provide clear and accessible information to education stakeholders;
- support data-informed decisions without replacing professional judgement;
- demonstrate the use of Business Intelligence within a higher education context.

## Business Problem

Educational institutions collect information about attendance, assessment results, engagement and student characteristics. However, these data may provide limited value when they remain in separate tables or spreadsheets.

This project converts the available data into a structured Business Intelligence solution capable of answering questions such as:

- How many students are passing or failing?
- Which students have been classified as high risk?
- How does engagement relate to academic outcomes?
- How does attendance vary across risk groups?
- Which students should be reviewed for possible intervention?

## Data Preparation

The original spreadsheet contained 1,000 records and 15 variables covering student identifiers, demographic characteristics, grade level, academic scores, attendance, study hours, internet access, lunch type, extracurricular participation and final results.

The preparation process included:

1. promoting the correct row as the table header;
2. assigning appropriate data types;
3. checking student identifier uniqueness;
4. checking for missing and duplicate records;
5. reviewing numerical values and category consistency;
6. creating calculated and classified fields;
7. separating descriptive attributes from performance measures.

Derived fields included average score, attendance category, engagement level and risk level.

### Source Dataset

![Original student dataset structure](screenshots/dataset-overview.png)

The source dataset was supplied for academic use and is not redistributed in this repository. The screenshot is included only to demonstrate the original data structure and uses synthetic student identifiers and names.

## Dimensional Data Model

The cleaned data were organised using a star schema.

![Power BI star schema](screenshots/power-bi-data-model.png)

The model is centred around `Fact_Student_Performance_Engagement`. This fact table contains measurable student performance and engagement information, including mathematics, reading and writing scores, average score, attendance rate, study hours and dimension identifiers.

The fact table is connected to the following dimensions:

| Dimension | Purpose |
|---|---|
| `StudentDimension` | Student characteristics and contextual attributes |
| `GradeDimension` | Student grade level |
| `AttendanceDimension` | Attendance classification |
| `EngagementDimension` | Engagement category and extracurricular participation |
| `RiskDimension` | Low, medium and high-risk classifications |
| `ResultDimension` | Pass and fail outcomes |

This structure reduces repetition, supports consistent filtering and improves the organisation of the analytical model.

## Fact Table

![Student performance and engagement fact table](screenshots/fact-table.png)

The fact table connects quantitative performance information with the relevant dimension keys. This enables Power BI to aggregate and filter the data across different student groups.

## Model Fields and Measures

![Power BI model fields and measures](screenshots/model-fields-and-measures.png)

The Power BI model includes measures used to calculate total students, average attendance, pass students, pass rate and high-risk students. These measures respond dynamically to dashboard filters.

## Dashboard Components

### KPI Cards

The dashboard displays four principal indicators: Total Students, Average Attendance, Pass Rate and High-Risk Students.

### Student Results

A donut chart compares the number and percentage of students who passed or failed.

### Parent Education

A horizontal bar chart compares students according to parental education level.

### Risk Segmentation

Students are divided into Low Risk, Medium Risk and High Risk groups. This classification is intended as an early-warning simulation rather than a trained machine-learning prediction.

### Engagement Analysis

A stacked column chart compares pass and fail outcomes across low, medium and high engagement levels.

### Attendance Analysis

Attendance is compared across risk groups and final outcomes to identify patterns requiring further investigation.

### Intervention Table

The intervention table provides student-level information including student ID, risk level, engagement level, attendance rate, average score and final result. This allows authorised users to move from general dashboard findings to cases requiring professional review.

## Analytical Approach

### Descriptive Analytics

The dashboard summarises current student performance, attendance, engagement and final outcomes.

### Diagnostic Analytics

Filters and visual comparisons help users investigate differences between student categories and explore possible factors associated with academic outcomes.

### Early-Warning Analysis

The project uses rule-based risk categories to highlight patterns that may require attention. The classification should not be interpreted as a validated predictive model.

### Prescriptive Support

The dashboard supports actions such as reviewing high-risk students, investigating low attendance, providing academic support, monitoring engagement and evaluating whether interventions improve later outcomes.

## Key Findings

The completed dashboard identifies:

- 517 students who passed;
- 483 students who failed;
- an overall pass rate of 51.70%;
- an average attendance rate of 89.88%;
- 147 high-risk students;
- 314 medium-risk students;
- 539 low-risk students.

These values describe the supplied dataset and should not be generalised to a real student population without further validation.

## Responsible Use

Student analytics can influence decisions affecting education and access to support. The dashboard should therefore assist human decision-makers rather than automatically determine student outcomes.

Appropriate use should include role-based access controls, data minimisation, secure storage, clear retention policies, regular accuracy checks, transparent risk criteria, human review before intervention and monitoring for bias or unintended consequences.

Sensitive student information should not be published in a public repository.

## Limitations

- The dataset was provided for coursework and does not represent a live institutional system.
- Risk groups are generated through transparent rules rather than a trained model.
- The dashboard uses historical data rather than real-time information.
- Statistical associations should not be interpreted as causal relationships.
- The model has not been validated for operational decision-making.
- The report may require Microsoft Power BI Desktop to open.

## Future Development

Future improvements could include:

- connecting the model to an institutional data warehouse;
- introducing scheduled data refreshes;
- creating historical trend analysis;
- recording and evaluating intervention outcomes;
- implementing role-based security;
- validating risk rules with academic support professionals;
- developing and evaluating an explainable predictive model;
- introducing anonymisation or pseudonymisation controls.

## Repository Structure

- `dashboard/` — Power BI project file
- `docs/` — complete project report
- `screenshots/` — dashboard, dataset and data-model evidence
- `.gitignore` — excluded local and temporary files
- `README.md` — project overview and documentation

## Project Report

A detailed explanation of the methodology, findings, limitations and recommendations is available in the complete [Student Retention Analytics report](docs/Student_Retention_Analytics.pdf).

## Opening the Power BI Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open `dashboard/Student_Retention_Dashboard.pbix`.
4. Review the data model, measures, filters and dashboard visuals.

Some data connections or refresh operations may require valid Microsoft Power BI access.

## Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX
- Microsoft Excel
- Dimensional modelling
- Star schema design
- Business Intelligence
- Data visualisation

## Authorship

This portfolio project was developed by **Felice Parrino**.

My individual work included:

- data review and cleaning;
- Power Query transformation;
- dimensional and star schema design;
- fact and dimension table creation;
- DAX measure development;
- dashboard design;
- analytical interpretation and recommendations;
- project presentation and documentation.

The original source dataset was supplied as part of an academic coursework activity and is not included in this repository.

## Disclaimer

This project is presented for educational and portfolio purposes. The dashboard is a simulation and must not be used to make real academic, disciplinary or welfare decisions. Risk indicators require contextual interpretation and professional human review.

## Author

**Felice Parrino**

Computer Science student based in London, with interests in Business Intelligence, human-centred systems, data analytics and responsible technology.
