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
