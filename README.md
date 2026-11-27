<div align="center">

# Repeat-Loan Retention Analysis

**A take-home assignment for a Data Analyst role in consumer lending: SQL, retention analysis and a Power BI dashboard.**

[**View the full solution →**](https://heissasss.github.io/retention-analysis/)

<br>

<img src="powerbi_dashboard.jpg" alt="Power BI retention dashboard" width="760">

</div>

---

## Tasks

| # | Topic | What was done |
|---|-------|---------------|
| 1 | Employees | SQL: employees with fewer than three tasks in progress |
| 2 | Loans | SQL: principal and interest totals per agreement, for agreements that paid both |
| 3 | Retention chart | Read a retention chart, found the patterns, made recommendations |
| 4 | Power BI | Interactive retention dashboard with a date hierarchy and a calendar table |

## Key findings (task 3)

The chart shows daily closed loan agreements (bars) and the share of clients who took a new loan 0, 1, 3 and 30 days after closing the previous one (lines).

1. **Volume is growing fast.** Daily closed agreements grew from about 4.5K to 11K between 2 and 20 September, about 2.4×. At this scale, a small change in retention means a large number of loans.
2. **Most clients come back within 1–3 days.** For agreements closed on 13–16 September:

   | Days after closing | Retention |
   |---|--:|
   | 0 | ≈37% |
   | 1 | ≈63% |
   | 3 | ≈72% |
   | 30 | ≈88% |

   The first day adds about +26 pp, the next two days add about +9 pp, and the remaining 27 days add only about +15 pp. **The first 1–3 days after closing are the best window for a repeat-loan offer.** About 12% of clients do not return even within 30 days.
3. **Retention drops sharply every seven days.** On 4, 11 and 18 September, same-day retention fell to ≈1–6% (vs ≈37% normally) and next-day retention to ≈31–40% (vs ≈63%). The weekly pattern points to something systemic, such as loan issuance being unavailable or scheduled maintenance, and is worth checking with the product team.

<img src="retention.png" alt="Retention chart" width="760">

## SQL (tasks 1–2)

| File | Task | Technique |
|------|------|-----------|
| [`sql/01_employees_with_few_tasks.sql`](sql/01_employees_with_few_tasks.sql) | Employees with fewer than 3 tasks | `LEFT JOIN` + `HAVING`, so employees with zero tasks are kept |
| [`sql/02_loan_payments.sql`](sql/02_loan_payments.sql) | Principal and interest per agreement | Aggregate each table in its own CTE, then `INNER JOIN`, so a many-to-many join cannot double the sums |

Both files include the test data, so they run as-is on MS SQL Server.

## Power BI dashboard (task 4)

- **Calendar table** linked to the fact table, so periods without data stay visible as gaps instead of disappearing.
- **Date hierarchy:** month (month-end date) → week (Monday date) → day, with drill-down.
- **Date slicer** limited to the last year.
- Test data: random retention values for the last seven months.

## Files

| File | Description |
|------|-------------|
| [`Marfin_Denis.ipynb`](Marfin_Denis.ipynb) | Notebook with SQL code, test data and results (in Russian, as submitted) |
| [`Marfin_Denis.pbix`](Marfin_Denis.pbix) | Power BI dashboard and data model |
| [`sql/`](sql/) | SQL solutions as standalone scripts |
| [`index.html`](index.html) | Solution web page |
| `retention.png`, `powerbi_dashboard.jpg` | Images used in this README |

**Stack:** SQL (MS SQL Server / T-SQL) · Power BI · DAX · Jupyter

---

**Author:** Denis Marfin, Data / BI Analyst · [GitHub](https://github.com/heissasss) · [Portfolio](https://heissasss.github.io)
