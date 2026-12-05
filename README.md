# Excel Sales Operations Analytics

Minor Project 5 — The Unlox Academy

## Overview
An Excel-based sales operations analysis covering 30 assessment questions. The workbook combines order, customer, product, sales representative and target data to answer business questions and identify data-quality issues.

## Analysis covered
- Lookup functions: VLOOKUP, INDEX/MATCH and multi-table lookups.
- Data cleaning: duplicate identifiers, whitespace, inconsistent case, invalid references and discontinued products.
- Conditional aggregation: revenue, order counts and performance metrics using criteria-based calculations.
- PivotTables: region/category revenue, monthly representative revenue, row percentages, quarterly revenue and average margin by city.
- Advanced analysis: ranking, running totals and top-N analysis.

## Selected findings
| Metric | Result |
| --- | ---: |
| Order rows analysed | 2,000 |
| Duplicate order identifiers | 20 |
| Customer names with whitespace issues | 15 |
| Orders with invalid customer references | 30 |
| Orders for discontinued products | 174 |
| South-region electronics revenue | INR 1,314,107.39 |

## How to review
Open the completed `.xlsx` workbook in Microsoft Excel. Review the five question worksheets and the five `Pivot_Q4_*` sheets. The original data sheets and supporting calculation sheets are retained. The PivotTables use joined helper data; refresh or rebuild the helper data if source records change. Quarterly grouping and order margin use helper columns. Check PivotTable rendering in desktop Excel before submission.

## Project preview
![Excel analytics output](excel_preview.png)

## Data and acknowledgement
The assessment data was supplied by The Unlox Academy. Publish the workbook and any screenshots only if sharing is permitted and no private information is exposed. ChatGPT assisted with formula development, verification, workbook organisation and documentation; review the calculations and adapt the work before submission.
