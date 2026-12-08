# Task 1: Data Cleaning and Preparation

## Project Overview

This project focuses on cleaning and preparing the UCI Online Retail dataset using Microsoft Excel as part of the SWYNEX Technologies Data Analyst Internship.

The objective was to inspect the dataset, identify data quality issues, make appropriate cleaning decisions, and prepare the data for subsequent analysis.

## Dataset Description

The dataset used is the UCI Online Retail dataset.

It contains transactional records from a UK-based online retail business between 1 December 2010 and 9 December 2011.

**Dataset source:** [UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

**Original dataset size:** 541,909 rows

**Columns:** 8

- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

## Tools Used

- Microsoft Excel

## Data Cleaning and Preparation Process

The following data quality checks and cleaning activities were performed:

### 1. Duplicate Records
- Identified duplicate records across all eight columns.
- Removed 5,268 exact duplicate rows.
- Remaining records: 536,641.

### 2. Missing Values
- Identified missing values in the CustomerID and Description columns.
- Retained records with missing CustomerID or Description where the remaining transaction information was available.
- Left missing values blank rather than inserting assumed or fabricated values.

### 3. Inconsistent and Unusual Descriptions
- Reviewed unusual product descriptions and formatting inconsistencies.
- Avoided changing ambiguous descriptions without sufficient evidence of the intended correction.

### 4. Unusual Numerical Values
- Investigated negative Quantity values and retained records that could represent returns, cancellations, or other adjustments.
- Retained negative UnitPrice records associated with descriptions such as "Adjust bad debt".
- Identified zero UnitPrice records and retained them pending further investigation rather than assuming they were errors.

## Cleaning Decisions

The cleaning process prioritised data integrity. Values were not automatically deleted or modified simply because they appeared unusual.

Potentially meaningful transactions were preserved, and uncertain records were not altered without sufficient evidence.

## Project Files

The original and cleaned datasets are stored in a single Excel workbook with separate worksheets:

- **Raw_Data:** Original dataset.
- **Cleaned_Data:** Dataset after the cleaning activities.

**[Access the Excel Workbook on Google Drive](https://docs.google.com/spreadsheets/d/1MQDQHjouTb0dBipSRWwnyCDMxBlr-8KA/edit?usp=sharing&ouid=108169560000269752801&rtpof=true&sd=true)**

The workbook is hosted on Google Drive because of its file size.

## Outcome

The dataset was inspected and cleaned using Microsoft Excel. Exact duplicate records were removed, missing values and unusual records were investigated, and potentially valid transactions were preserved for further analysis.

## Internship

Completed as part of Task 1 of the SWYNEX Technologies Data Analyst Internship.

