# HIRELYTICS – Recruitment & Workforce Analytics

## Project Overview

HIRELYTICS is an end-to-end data analytics project designed to analyze recruitment operations and workforce performance.

The project integrates data from multiple business systems, processes it using Python, builds a dimensional data model, and presents actionable insights through interactive Power BI dashboards.

## 1. Data Sources

The project integrates data from four main business sources:

| Data Source | Description |
|---|---|
| **ATS (Applicant Tracking System)** | Candidates, applications, recruiters, interviews, assessments, offers, and recruitment sources. |
| **HR (Human Resources)** | Employee information, positions, performance reviews, HR assessments, and scores. |
| **WFM (Workforce Management)** | Employee attendance data. |
| **QA (Quality Assurance)** | Quality control definitions, targets, and interventions. |

These sources provide a comprehensive view of the recruitment lifecycle and workforce operations.

## 2. ETL Process

<img width="1672" height="941" alt="fb0beaca-7664-44ff-81a7-b37726f4e1af" src="https://github.com/user-attachments/assets/26d2a7ae-e88a-4c22-83aa-252dbe5c4a9a" />


The ETL pipeline was implemented using **Excel and Python** to consolidate and prepare data from multiple sources.

The process consists of three main stages:

**1. Extract**
- Collecting data from ATS, HR, WFM, and QA systems.
- Consolidating the extracted datasets in Excel.

**2. Transform**
- Using Python to clean and process raw datasets.
- Handling data inconsistencies and preparing structured datasets.
- Transforming data into a consistent format for analysis.

**3. Load**
- Preparing the processed data for the dimensional model.
- Organizing data into Fact and Dimension tables.
- Establishing relationships to support reporting and analysis.

### ETL Workflow

`ATS + HR + WFM + QA → Excel → Python ETL → Dimensional Data Model → Power BI`

## 3. Dimensional Data Model

<img width="1672" height="941" alt="1ca1dd75-203d-469b-9f86-71dfff7b9a82" src="https://github.com/user-attachments/assets/c4d4ab26-d17e-4287-9f0c-5ce1e440d435" />

A dimensional data model was designed to organize recruitment and workforce data into multiple Fact and Dimension tables.

### Fact Tables
The model includes multiple fact tables covering different business processes, such as:
- Applications and recruitment events.
- Interviews and assessments.
- Attendance and employee retention.
- Employment, exits, and performance events.
- Training and KPI tracking.

### Dimension Tables
Shared dimensions provide descriptive information and enable analysis across different business processes, including:
- Candidates and applications.
- Positions and departments.
- Recruiters and interviewers.
- Employees and teams.
- Sources and KPI targets.

The model uses shared dimensions to connect related business processes while keeping fact tables separate, supporting consistent and flexible analysis.

## 4. Power BI Dashboards

The project includes five interactive dashboard pages, each focusing on a different aspect of recruitment and workforce analytics.

### 1. Executive Overview

<img width="1286" height="722" alt="Overview" src="https://github.com/user-attachments/assets/e5308f01-4155-455e-a617-a4563cc538ab" />

Provides a high-level summary of recruitment performance through key KPIs, recruitment funnel analysis, application trends, hiring distribution, and application status.

### 2. Funnel & Pipeline

<img width="1282" height="726" alt="Funnel   Pipeline" src="https://github.com/user-attachments/assets/4ab18b07-0da0-49bb-bc87-740f541e9758" />

Analyzes candidate progression through recruitment stages, conversion rates, drop-offs, assessment results, interview attendance, and open applications.

### 3. Sourcing & Channels

<img width="1282" height="732" alt="Sourcing   Channels" src="https://github.com/user-attachments/assets/a894d19a-2d6f-4c20-80a6-735bec060dfb" />

Evaluates recruitment channel effectiveness by analyzing application volume, interview rates, offer rates, hire rates, and successful hiring sources.

### 4. Recruiter & Interviewer Performance

<img width="1281" height="723" alt="Recruiter   Interviewer Performance" src="https://github.com/user-attachments/assets/3ef1c0d7-5877-4395-be25-898bae88478f" />

Monitors recruiter productivity and interviewer performance through application assignments, invitation rates, interview attendance, scores, cancellations, and hiring outcomes.

### 5. Offers, Hires & Onboarding

<img width="1278" height="718" alt="Offers, Hires   Onboarding" src="https://github.com/user-attachments/assets/1f3caf78-bca5-4e6e-999b-58a8bfb856ac" />

Tracks the offer and hiring journey, including offer acceptance, pre-start no-shows, time-to-hire, probation completion, and employee onboarding progress.

## 5. Key Insights

The dashboards help stakeholders identify important recruitment and workforce trends, including:

- Identifying recruitment sources with higher hiring conversion rates.
- Detecting bottlenecks and candidate drop-offs across recruitment stages.
- Evaluating recruiter productivity and interviewer performance.
- Monitoring offer acceptance and pre-start no-show rates.
- Measuring time-to-hire and probation completion.
- Tracking workforce attendance, retention, and performance.

## 6. Tools & Technologies

- **Microsoft Excel:** Data collection and consolidation.
- **Python:** Data cleaning, transformation, and ETL.
- **Power BI:** Data modeling, DAX calculations, and interactive dashboards.
