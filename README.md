# From Disconnected Spreadsheets to a Business Dashboard

**Portfolio project · Meryulis Zambrano**

*Versión en español: [README_ES.md](README_ES.md)*

## The Business Problem

**Northline Digital Solutions** is a small **fictitious** IT services company in British Columbia. It offers custom software development, web development, business analytics, process automation, AI and API integrations, cybersecurity assessments, web hosting and technical support.

Like many small companies, it runs its operations in **five separate files**, each kept by a different person. Because nothing is connected, management cannot easily answer basic questions:

- *How much do clients owe us, and for how long?*
- *Did we invoice every completed project?*
- *Which services bring in the most revenue, and which are growing?*

This project connects the five files and turns them into reliable business information, the same way many small companies move from spreadsheets to dashboards.

> **Note:** all the data is invented and was generated for this portfolio. The company and its clients do not exist.

## Project Phases

| Phase | Tool | Status |
|---|---|---|
| **1. Data cleaning and integration** | Python (pandas) in Google Colab | ✅ Complete |
| **2. Relational database** | MySQL | ⏳ Coming next |
| **3. Management dashboard** | Power BI | ⏳ Coming next |

## Repository Contents

| File | Description |
|---|---|
| `Part1_Data_Cleaning.ipynb` | Phase 1 notebook (English) |
| `Part1_Data_Cleaning_ES.ipynb` | Phase 1 notebook (Spanish) |
| `raw_data_northline.zip` | The five original "messy" files |
| `README.md` / `README_ES.md` | This file (English and Spanish) |

## The Raw Data

| File | Kept by | Content | Main problems |
|---|---|---|---|
| `clients.xlsx` | Office manager | 54 rows | Title rows above the header, duplicate clients, 4 spellings of "BC", mixed date formats |
| `projects.xlsx` | Project leads | 138 rows | 30 spellings for 8 services, 14 for 4 statuses, amounts as text (`$19,500`, `27,000.00 CAD`) |
| `recurring_plans.csv` | Operations | 42 plans | Inconsistent plan names |
| `invoices.xlsx` | Bookkeeper | 2 sheets (2025, 2026) | Different date conventions per sheet, Excel serial dates, duplicate invoices, missing project numbers |
| `bank_payments.csv` | Bank export | 678 rows | Month/day/year dates, truncated client names, bank fees mixed in, invoice numbers written 6 different ways or missing |

## Phase 1 — What the Notebook Does

1. **Profiles** the data quality of every file.
2. **Reusable cleaning functions** for names, amounts and dates (`name_key`, `parse_money`, `parse_date`).
3. **Creates a client master** with a `client_id` and connects every file to it, including the bank's truncated names.
4. **Standardizes** services, statuses and plans.
5. **Recovers** missing project numbers on invoices (client + service + amount).
6. **Matches every payment to an invoice:** by the reference text, or by client and amount when the reference is missing.
7. **Calculates accounts receivable** and aging buckets as of Nov 30, 2026.
8. **Business checks:** unbilled completed projects, revenue by service line and monthly recurring revenue.
9. **Records every problem** in a data quality log.
10. **Exports five clean, related tables** for MySQL.

## Key Findings

| Result | Value |
|---|---|
| Problems found and fixed | 17 types |
| Payments matched to an invoice | 655 of 655 (605 by reference, 50 by client + amount) |
| Total owed by clients (Nov 30, 2026) | **$169,486**, of which **$34,123** is 90+ days overdue |
| Completed projects never invoiced | **7 projects, $91,750** (2 marked "Yes" as invoiced in the spreadsheet) |
| Revenue growth | **+30%** (2025 vs. Jan–Nov 2026) |
| Monthly recurring revenue | **$10,541** |

- **Revenue leakage:** completed projects that were never invoiced could only be found by connecting the project records with the invoices; the manual "Invoiced?" column was not reliable.
- **Changing service mix:** business process automation more than doubled, AI integration is new in 2026, and recurring support plans doubled.

## Clean Data Model (output of Phase 1)

```
clients (client_id)
 ├── projects (project_id → client_id)
 ├── recurring_plans (plan_id → client_id)
 └── invoices (invoice_no → client_id, project_id)
       └── payments (payment_id → invoice_no)
```

## How to Run

1. Open `Part1_Data_Cleaning.ipynb` in Google Colab.
2. Unzip `raw_data_northline.zip` and upload the five files with the folder icon (📁 → Upload).
3. Run all cells (**Runtime → Run all**). The clean tables are saved as `clean_tables.zip`.

## Tools

Python · pandas · NumPy · Matplotlib · Regular expressions · Google Colab · GitHub *(next: MySQL · Power BI)*

## Why This Project

In my previous work in accounts receivable, I connected billing records with operations data and found completed work that had never been invoiced, which helped recover two years of unpaid receivables. This project shows the same process with Python, SQL and BI tools.

---
*AI tools (Claude) were used to support data generation, code development, code review, visualizations and report writing.*
