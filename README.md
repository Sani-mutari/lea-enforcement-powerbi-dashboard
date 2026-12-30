# LEA Enforcement Dashboard (Power BI)

A three-page Power BI report for a fintech compliance team. It tracks requests from law enforcement agencies (LEAs), Post No Debit (PND) blocks and court orders, and how quickly the team responds.

> **Synthetic data.** Every customer, account number, case reference, court order and handler in this project is fictional and was generated for portfolio practice. Agency names are used for realism only; the figures do not represent real records of any agency or company.

![Overview](docs/images/01-overview.png)

## What the report answers

| Page | Question it answers |
|---|---|
| **Overview** | How many requests come in, how many are still open, and what needs action now? |
| **PND & Court Orders** | Which blocks are active, which are past their lift date, and which had no court order? |
| **Team & Turnaround** | How long do requests take, who is handling them, and what has waited longest? |

Year, Agency, State and Handler filters carry across all pages.

![PND and court orders](docs/images/02-pnd-and-court-orders.png)

![Team and turnaround](docs/images/03-team-and-turnaround.png)

## Key figures (synthetic data to 29 December 2026)

- 72 of 2,000 requests are still open, and 60 of those have waited more than 30 days.
- 81 PNDs are past their lift date, the longest by 688 days.
- 371 of 1,358 PND requests came without a court order.
- Requests take 4.2 days on average, and 76% close within 5 days. Five days is a benchmark chosen for this report, not a regulatory limit.

## Model

| Table | Purpose |
|---|---|
| `EnforcementData` | One row per request, with calculated turnaround, open age and overdue bands |
| `Calendar` | Date table: active link on date received by the team, inactive link on date treated |
| `Key Measures` | 50 DAX measures in folders |

**Date correction.** In the source workbook, day and month are swapped in the letter and received dates whenever the day is 12 or lower. Power Query swaps them back. If the workbook is corrected, set the `FixSwappedDates` parameter to `false`. The `Date Order Errors` measure should always be 0.

## Open it

1. Clone the repository and open `LEA Enforcement Dashboard.pbip` in a recent version of Power BI Desktop.
2. Go to **Transform data > Edit parameters** and set `SourceFile` to the full path of your workbook. It needs an Excel table named `EnforcementData` with the columns listed in `EnforcementData.tmdl`.
3. Select **Refresh**.

The source workbook is not included, so the report opens empty until you connect one.

## Structure

```
LEA Enforcement Dashboard.pbip
LEA Enforcement Dashboard.Report/          pages and visuals (PBIR)
LEA Enforcement Dashboard.SemanticModel/   tables, measures and queries (TMDL)
docs/images/                               screenshots
```
