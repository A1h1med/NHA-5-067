Project Overview
Hirelytics integrates data from several organizational areas:

Applicant tracking and recruitment
Candidate and interviewer information
Applications, offers, interviews, and hires
Employee teams, positions, training, exits, and performance
Workforce attendance
Quality assurance KPIs and targets
The ETL pipeline organizes the source data into a star-schema data warehouse for reporting and analysis.

Data Pipeline
The ETL notebook performs the following operations:

Loads the Excel source workbook.
Reads ATS, HR, WFM, and QA sheets.
Checks referential integrity and primary keys.
Validates nulls, dates, experience values, and cross-table relationships.
Applies basic transformations and null handling.
Builds dimensions and fact tables.
Loads the transformed data into SQL Server.
Performs post-load validation.
The pipeline is configured to stop before loading if a data-quality check fails.

Source Data Areas
The source workbook is expected to contain sheets for:

Candidates, recruiters, interviewers, sources, applications, interviews, assessments, and offers
Positions, teams, employees, hires, training, assignments, exits, and performance events
Attendance records
KPI definitions, targets, and observations
The included source profiles contain more than 500,000 source rows across ATS, HR, WFM, and QA datasets.

Requirements
Microsoft Power BI Desktop
Microsoft SQL Server
SQL Server Management Studio, recommended
Python 3
Jupyter Notebook or JupyterLab
Python packages:
bash
pip install pandas numpy openpyxl pyodbc
Microsoft ODBC Driver 17 or 18 for SQL Server
Windows Authentication or SQL Server credentials
Setup
1. Clone the repository
bash
git clone https://github.com/nhahub/NHA-5-067.git
cd NHA-5-067
2. Configure the ETL notebook
Open Hirelytics_ETL.ipynb and update the configuration values as needed:

Python
SOURCE_XLSX = "Hirelytics_Source.xlsx"
SERVER = r"localhost\SQLEXPRESS"
DATABASE = "HirelyticsDWH"
SCHEMA = "dbo"
AUTH = "windows"
Authentication can use Windows Authentication or a SQL login:

Python
AUTH = "windows"
# or
AUTH = "sql"
Add the source Excel file to the repository directory or update SOURCE_XLSX with the correct path.

3. Restore or create the data warehouse
Extract HirelyticsDWH.zip and deploy or restore the database objects in SQL Server.

The notebook expects the target database and destination tables to exist before loading.

4. Run the ETL
Run Hirelytics_ETL.ipynb from top to bottom.

The notebook:

Generates a data-quality report
Maps the notebook model to configured SQL Server table names
Loads parent tables before fact tables
Supports bulk loading with fast_executemany
Performs post-load record-count and validation checks
5. Open the Power BI report
Open Hirelytics Dashboard.pbix in Power BI Desktop and update the SQL Server data source if necessary.

Data Model
The pipeline uses dimension and fact tables covering areas such as:

Cities
Departments
Positions and roles
Teams
Candidates and employees
Recruiters and interviewers
Sources
KPIs and KPI targets
Dates
Applications and recruitment events
Interviews and assessments
Offers and hires
Training and status history
Exits
Weekly KPIs
Attendance
Performance events
Retention
Analytics and Reporting
The Power BI dashboard can be used to analyze:

Candidate application and recruitment funnels
Interview and assessment outcomes
Offer and hire conversion
Employee training and performance
Workforce attendance
Recruitment and workforce KPIs
Retention and exit trends
Quality assurance performance against targets
Data Quality
The project validates:

Missing or duplicate primary keys
Referential integrity between source tables
Mandatory fields and blank text values
Application and hiring date sequences
Interview completion dates
Exit dates relative to hire dates
Plausible date ranges
Negative or unrealistic experience values
Post-load table counts and schema consistency
Notes
The repository does not declare a software license.
The source workbook referenced by the notebook is not included in the currently visible repository files.
Table names and column mappings may need adjustment to match the restored warehouse.
SQL Server and Power BI configuration are environment-specific.
Avoid committing credentials or private source data.
