# Procure-to-Pay (PTP) Payment Delay Analysis (Power BI)

Executive operations dashboard built in Power BI from ERP invoice and vendor data, measuring on-time payment (OTP) against a 90% SLA target.

## Dashboard

![PTP Dashboard](images/dashboard.png)

## Business problem
Late and blocked supplier invoices strain vendor relationships and risk missed SLAs. Finance had no single view of how many invoices were delayed or why.

## Tools
Power BI, Power Query, DAX

## Dataset
- `erp_invoices_extract.csv`: 4,500 invoices (invoice, posting, due and payment dates, amount, block reason, status)
- `erp_vendor_master.csv`: 50 vendors (country, category, payment terms)

## What I did
- Loaded both CSVs with Power Query and set data types
- Related Vendors to Invoices on Vendor_ID (one-to-many)
- Wrote DAX measures for OTP rate, delayed invoices, blocked value, average delay and projected OTP
- Built a one-page dashboard: KPI cards, root-cause and vendor charts, vendor OTP table and SLA gap recovery table

## Key insights
- OTP is 62.27% against a 90% SLA target (27.7 points below)
- 1,698 invoices (37.7%) are delayed, holding $6.17M, with an average delay of 11.6 days
- Workflow Approval Pending and Missing Goods Receipt cause 78% of delayed invoices ($4.90M of $6.17M)
- Delays are spread across vendors: the worst vendor holds only 2.6% of delays, which points to an internal process problem
- Fixing the two main blocks is projected to lift OTP from 62.3% to 85.4%

## Files
- `data/`: source CSV files
- `PTP_Operations_Dashboard.pbix`: Power BI dashboard file
- `PTP_Operations_Dashboard.pdf`: dashboard report
- `PTP_Payment_Delay_Analysis.pptx` and `.pdf`: project presentation
- `images/`: dashboard screenshot
