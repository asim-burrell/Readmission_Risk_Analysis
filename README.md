# Readmission Risk Analysis

## Objective:  
When patients are readmitted to hospitals within 30 days, not only can this raise concerns for quality of care, but hospitals will also face steep financial penalties. In this project, I aim to review public patient data from 130 U.S. Hospitals over the span of 10 years, and identify risk factors that contribute unplanned readmissions.

## Techniques, Tools & Data Used:
* **Data:** Diabetes 130-US Hospitals for Years 1999-2008
* **MySQL Workbench**
* **SQL Techniques Used:** Case When, CTEs, Window Functions (RANK, NTILE), Subqueries, JOINs
     
## Workflow:
* **Importing & Cleaning Data:** Replacing '?' values with NULLs, filtering to account for each patients first encounter, excluding patients given 'expired' or 'hospice' disposition codes, and removing columns mainly composed of unusable data. 
* **Exploratory Analysis:** Establishing baseline readmission rates per patient age, admission/diagnosis categories
* **Advanced Analysis:** Developed a CTE-based analysis isolating high-risk patients, using window functions to evaluate patient risk rankings, examine relationship between medication use and diagnosis counts, and identified diagnosis groups having elevated readmission rates
* **Findings:** Compiled findings into 4 core findings which impact this projects objective.

## SQL Techniques Explained:
* **CTEs:** Staging cleaned data in a temporary, named dataset for use throughout analysis.
* **CASE WHEN:**: Utilized to transform numeric variables into meaningful analytical categories for patient risk assessment.
* **Multi-Table Joins:** Utilized for joining primary dataset to IDS mapping table to then convert numeric admission type values into descriptive readable labels.
* **Window Functions**: **RANK() OVER()** Used to assess medication-based risk within age groups and **NTILE** for dividing population into four approximately risk-based quartiles

## Key Findings Through Analysis:
* Both **Circulatory** and **Diabetic** admissions carry the highest admission volume and readmission rates among all diagnosis types with rates exceeding the average readmission rate.
* **Changes in medication** prior to discharge leads to increased readmission rates, suggesting potential association between the two. 
* Patients with **longer hospital stays** are more likely to be readmitted, suggesting potential relationship between length of stay and readmission likelyhood.
* **Discharge type** assigned to patient greatly impacts readmission rates. Patients discharged to other care facilities exhibit higher readmission rates than those discharged home. 

## My Recommendations based on findings:
* Given the higher rates of readmission for patients diagnosed with Circulatory and Diabetic diagnosis, prioritization extra care coordination advised.
* Enhanced discharge planning and increased post discharge follow-ups for patients with extended stays.
* Improve patient medication education with detailed guidance on medication dosages, instructions and potential side effects in effort to reduce readmission risk. Pair with post discharge follow-ups.
* Prioritize communication between care facilities prior to discharge, improved discharge planning, and identification of patients that will require additional monitoring when discharging patients to external care facilities.
