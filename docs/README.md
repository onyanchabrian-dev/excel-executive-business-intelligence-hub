# Documentation Guide

This folder contains supporting documentation for the Excel Executive Business Intelligence Hub.

## Start here

- [Project README](../README.md) — purpose, dashboard pages, sample-data metrics, workbook architecture and usage.
- [Data dictionary](../DATA_DICTIONARY.md) — field and data definitions.
- [Excel workbook](../workbook/Executive_Business_Intelligence_Hub.xlsx) — the interactive portfolio artifact.
- [Screenshots](../screenshots/) — visual previews of the workbook.

## Workbook areas

The project README describes the workbook as having these logical areas:

- HOME — navigation and overview
- EXECUTIVE — management KPI view
- SALES — sales performance analysis
- CUSTOMERS — customer analysis
- PRODUCTS — product performance
- INSIGHTS — findings and suggested management actions
- CONTROL — KPI definitions and data-quality controls
- DATA_RAW and DATA_CLEAN — raw and prepared data layers
- CALCS — analytical support

Use the workbook itself as the source of truth for the current sheet names and formulas.

## Data and interpretation

The reported figures are derived from the project's sample dataset. They are illustrative portfolio results, not actual client outcomes. Refer to the root README for the stated sample-data scope and figures.

## Reproducibility

1. Download the workbook from the workbook/ directory.
2. Open it in a compatible desktop version of Microsoft Excel.
3. Begin at the HOME sheet.
4. Review CONTROL for KPI definitions and data-quality indicators.
5. Inspect the raw, cleaned and calculation layers when validating a result.

Formula behavior, macros, external links and refresh requirements should be verified in Excel before making claims about automation or cross-platform compatibility.

## Safe handling

Do not add confidential business data, personal customer information, passwords or API credentials to the workbook or repository. Use synthetic or authorized sample data in public demonstrations.
