# Data Cleaning and Reporting Automation

![Project overview](https://raw.githubusercontent.com/chaituuu007/data_cleaning_reporting_automation/main/assets/project-overview.svg)

A packaged set of data-cleaning and reporting deliverables. This repository contains the generated output workbooks and report image; it does not currently include the original scripts or notebook used to produce them.

## Included deliverables

Download **[Data_Cleaning_Reporting_Automation.zip](Data_Cleaning_Reporting_Automation.zip)**. The archive contains:

- `raw_data.xlsx` — input workbook
- `cleaned_data.xlsx` — cleaned workbook
- `summary_report.xlsx` — summary workbook
- `department_report.png` — department report image

## How to inspect

1. Download and extract the ZIP archive.
2. Open the Excel workbooks in Microsoft Excel or LibreOffice Calc.
3. Review the department report image.

## Validation

GitHub Actions checks ZIP integrity, verifies that all expected deliverables are present, opens each Excel workbook to confirm it is readable, and checks the PNG file signature.

## Reproducibility

The repository currently contains output files only. The original cleaning and report-generation process cannot be rerun from this repository until the source notebook or scripts, input data, and dependency list are added. No reproducibility claim is made for the packaged outputs.

## Suggested next step

Add the original Python notebook or scripts and a concise explanation of the cleaning rules, transformations, and business metrics to make the project fully reproducible.
