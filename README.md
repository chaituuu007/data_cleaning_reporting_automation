# Data Cleaning and Reporting Automation — Output Package


<p align="center">
  <img src="assets/project-overview.svg" alt="data_cleaning_reporting_automation project overview" width="100%">
</p>


<p align="center">
  <img src="assets/project-overview.svg" alt="data_cleaning_reporting_automation project overview" width="100%">
</p>

This repository currently contains a packaged set of data-cleaning and reporting deliverables. It does **not** include the Python/Java source code needed to reproduce the processing steps.

## Included files

The archive `Data_Cleaning_Reporting_Automation.zip.zip` contains:

- `raw_data.xlsx` — input workbook
- `cleaned_data.xlsx` — cleaned workbook
- `summary_report.xlsx` — summary workbook
- `department_report.png` — report image

The archive is a valid ZIP file. Its filename has a duplicated `.zip` suffix; you can rename it locally to `Data_Cleaning_Reporting_Automation.zip` after downloading if your archive utility has trouble recognizing it.

## How to inspect the deliverables

1. Download the archive from this repository.
2. Extract it with 7-Zip, WinRAR, or your operating system's archive utility.
3. Open the three Excel workbooks in Microsoft Excel or LibreOffice Calc.
4. Review the department report image.

## Validation status

GitHub Actions checks the archive's integrity, confirms that the expected files exist, opens the Excel workbooks to verify that they are readable, and checks the PNG file signature.

**Runtime limitation:** The repository does not contain source scripts or a documented execution environment. Therefore, the original data-cleaning/report-generation process cannot currently be rerun from this repository. Add the source notebook or scripts and dependency list to make the project reproducible.

## Suggested improvement

Include the original input dataset, cleaning code, reporting code, and a short explanation of the transformations and business metrics. Do not describe the outputs as reproducible until those source steps are included.
