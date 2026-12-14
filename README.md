# Procurement Spend & Supplier Performance Analytics
**Dahyun Kim | University of Illinois Chicago | December 2026**

Independent, AI-assisted case study inspired by public transit fare collection manufacturing. All 2025 ERP records, supplier identities and prices are synthetic. No affiliation with Genfare or SPX Technologies.

![Portfolio brief preview](dashboard_preview.png)

## Business objective
Evaluate purchasing costs, price variance, delivery reliability and inspected quality, then prioritize supplier reviews and potential cost improvements.

## Key results
| Metric | Result |
|---|---:|
| Raw / clean PO lines | 5,025 / 5,000 |
| Materials / fictional suppliers | 100 / 15 |
| Actual spend | $25,578,274.03 |
| Standard spend | $25,491,580.42 |
| Net PPV (unfavorable) | +$86,693.61 (0.34%) |
| On-time delivery | 88.14% (4,407 of 5,000) |
| Average lead time | 8.96 calendar days |
| Inspected-unit defect rate | 2.35% (3,006 / 127,835) |
| Suppliers requiring review | 5 of 15 |
| Review supplier spend | $9,119,483.91 (35.65%) |
| Mechanical spend | $8,039,860.96 |
| Hypothetical 2% price reduction | $160,797.22 |

## Workflow
1. **Raw_ERP → Clean_ERP_PQ:** normalize material and supplier IDs, exclude 10 nonpositive-quantity records and 15 duplicate PO IDs; validate master data.
2. **Clean_ERP_PQ → Clean_PO:** link existing records using INDEX; enrich with material categories and standard costs. Calculate spend, PPV, on-time flag, lead days and order month.
3. **KPI_Summary / Supplier_Scorecard:** calculate performance metrics and score suppliers (45% delivery, 35% quality, 20% price).
4. **Pivot_Analysis → Dashboard_Interactive:** six PivotTables, four PivotCharts, six KPI cards and a shared category slicer.
5. **Recommendations:** evaluate delivery corrective actions, quality/pricing review, quote benchmarking, sourcing exposure and data governance.

## Findings and recommendations
- SUP12: OTD 76.29% vs. 95% target; investigate late deliveries and request corrective action.
- SUP06: lowest score (63.4/100); review quality and pricing.
- Review suppliers: SUP03, SUP06, SUP09, SUP12, SUP15; evaluate qualified alternatives before sourcing changes.
- Mechanical is the largest category (31.43% of spend). A 1%, 2% or 3% price reduction on all Mechanical spend implies $80,398.61, $160,797.22 or $241,195.83, respectively. This is not limited to flagged suppliers and is not realized savings.

## Reproduce in Excel
Open `Dahyun_Kim_Procurement_Analytics.xlsx` using Microsoft Excel for Windows. Review `Read_Me` and `Assumptions`, then open `Dashboard_Interactive`. Select a category or multiple categories using the slicer; clear the filter to see total results. For changes to existing rows: refresh `Clean_ERP_PQ`, recalculate (`Ctrl+Alt+F9`), then refresh the PivotTables. Check `Data_Quality`, `Clean_PO`, and `KPI_Summary`.

## Deliverables
- `Dahyun_Kim_Procurement_Analytics.xlsx`: original final interactive workbook, preserved unchanged.
- `01_Executive_Summary.pdf`: management summary.
- `02_Portfolio_Brief.pdf`: one-page visual portfolio.
- `03_Technical_Case_Study.pdf`: methodology, metrics, actions and verification.
- `dashboard_preview.png`: static preview of the redesigned portfolio brief, based on workbook values; not an Excel screenshot.

## Limitations
Order dates span Jan 1 to Dec 9, 2025; December is a partial period. Only fully received PO lines are included. Quality is measured on inspected units, not all received units. Positive PPV is unfavorable; favorable PPV is not realized savings. The 2% scenario is an assumption, not a negotiation outcome. Fixed 5,000-row analysis ranges are not automatically expandable. The saved workbook was independently checked for data and calculation consistency; live Excel refresh was not executed during this file inspection. See `Release_Notes.txt` for display-only fixes and publishing checks.

## Tools
Microsoft Excel, Power Query, PivotTables, PivotCharts, XLOOKUP, INDEX, SUMIF/SUMIFS, COUNTIF, data validation, KPI reporting, scenario analysis.
