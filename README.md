# PowerQuery Financial Analyzer & Cost Control Toolkit

## Overview
This is an open-source toolkit designed to automate complex cost control calculations, contractor invoice parsing, and financial data consolidation using Power Query (M-Code). 

## The Problem
Financial analysts and cost control accountants often spend hours manually merging contractor invoices, standardizing data formats, and calculating project costs. Manual entry increases the risk of errors in large-scale construction or corporate budgets.

## The Solution
This toolkit provides a ready-to-use Power Query script that:
- Automatically extracts and merges data from multiple contractor tables.
- Standardizes data types (Dates, Text, Numbers) for accurate reporting.
- Dynamically calculates the `Total_Cost` per invoice line item (Qty * Rate).
- Sorts all financial records chronologically for immediate dashboard integration.

## How to Use
1. Input your raw invoice data into the designated contractor tables.
2. Run the provided `PowerQuery_Script.m` script.
3. The output will be a clean, consolidated dataset ready for Pivot Tables or Power BI dashboards.
