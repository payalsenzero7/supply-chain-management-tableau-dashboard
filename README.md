# Supply Chain Management Analytics Dashboard

An interactive Tableau workbook covering sales performance, regional and state-level trends, and inventory health — built as the single operational view that replaces scattered spreadsheets.

![Tableau](https://img.shields.io/badge/Tableau-18.1-blue)

---

## Why this exists

Reviewing sales and stock by region meant pivoting between exports. This dashboard consolidates it into one filterable view: management can drill from total sales down to a single store without asking for a new report.

---

## What's inside

The workbook ships as a **`.twbx` packaged workbook** (12 MB) — a zipped bundle containing the `.twb` XML definition plus an embedded `.hyper` extract, so it opens with no live database connection.

**13 worksheets:**

| Worksheet | Answers |
|---|---|
| `Total Sales` | Headline revenue figure |
| `Sales Growth %` | Period-over-period growth |
| `YTD QTD MTD SALES` | Performance against year / quarter / month to date |
| `MONTHLY TREND` | Seasonality across the year |
| `Daily Trend` | Day-level movement |
| `Region Sales` | Where revenue comes from by region |
| `State wise Sales` | The same view one level finer |
| `Sales by Category` | Category mix |
| `Top 5 Stores` / `TOP #5 STORES` | Best performing locations |
| `Inventory in Hand` | Current stock position |
| `Inventory Value` | Stock valued, not just counted |
| `INVENTORY HEALTH` | Combined stock health view |

**1 dashboard:** `Dashboard 1` — assembles the above into the management-facing view.

**Data model:** a federated data source over dimensional tables (`D_STORE`, `D_PRODUCT`, `D_CUSTOMER`), fact tables (`F_Sales`, `F_POINT_OF_SALE`) and an inventory layer (`F_INVENTORY`), with a hyper extract for performance.

---

## How to open it

**Tableau Desktop** — download the `.twbx` and double-click it. Tableau 2018.1 or later.

**Tableau Public** (free) — *File → Open* the workbook, then *Server → Tableau Public → Publish*. This is the easiest way to get a shareable live link; the published viz can then be embedded anywhere, including on a portfolio site.

**Tableau Reader** (free, view-only) — install it to review the dashboard without a Desktop licence.

---

## Notes

- The 12 MB size is almost entirely the embedded extract. For a lighter repo, connect the workbook to the source database instead of an extract and Tableau will generate the extract locally.
- The workbook was authored in Tableau 2018.1. Opening in a much newer version is fine, but saving will upgrade the file format.

---

## Related

The analytical groundwork for this dashboard — cleaning, KPI definitions and the delay/profit analysis behind the operational numbers — is in the companion notebook:
[supply-chain-management-project](https://github.com/payalsenzero7/supply-chain-management-project)
